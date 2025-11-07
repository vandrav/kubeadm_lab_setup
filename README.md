# Kubernetes Testbed Setup: 1 Cluster Node + 2 Vanilla Nodes

This document outlines the procedure to set up a three-VM environment. This environment consists of one fully functional single-node Kubernetes cluster (VM 1) and two "vanilla" VMs (VM 2 & VM 3) that have the `kubeadm` binary installed but are not part of any cluster.

## Prerequisites

  * **3 Virtual Machines:**
      * 1 VM for the cluster
      * 2 VMs for the vanilla setup
  * **OS:** Ubuntu 22.04 LTS (or a similar `apt`-based distribution).
  * **Permissions:** `sudo` or `root` access on all three VMs.
  * **Hardware (Recommended):** At least 2 CPUs and 4GB RAM for the cluster VM.
  * **Network:** All VMs should have network connectivity to each other and to the internet.

-----

## Part 1: The Single-Node `kubeadm` Cluster (VM 1)

Follow these steps on the **one VM** you want to become your working Kubernetes cluster.

### 1.1. Prepare the Node (Kernel & Swap)

1.  **Disable Swap:** Kubernetes requires swap to be disabled.

    ```bash
    # Disable swap for the current session
    sudo swapoff -a

    # Disable swap permanently by commenting it out in /etc/fstab
    sudo sed -i '/ swap / s/^\(.*\)$/#\1/g' /etc/fstab
    ```

2.  **Load Kernel Modules:**

    ```bash
    # Load overlay and br_netfilter modules
    sudo modprobe overlay
    sudo modprobe br_netfilter

    # Create a config file to load these modules on boot
    cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
    overlay
    br_netfilter
    EOF
    ```

3.  **Set Kernel Parameters:**

    ```bash
    # Set required sysctl parameters for Kubernetes networking
    cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
    net.bridge.bridge-nf-call-ip6tables = 1
    net.bridge.bridge-nf-call-iptables = 1
    net.ipv4.ip_forward                 = 1
    EOF

    # Apply sysctl parameters without reboot
    sudo sysctl --system
    ```

### 1.2. Install Container Runtime (containerd)

1.  **Install Prerequisites and Add Docker's GPG Key:**
    *(We use the Docker repo because it provides the `containerd.io` package).*

    ```bash
    sudo apt-get update
    sudo apt-get install -y ca-certificates curl gpg

    sudo install -m 0755 -d /etc/apt/keyrings
    curl -fsSL https://download.docker.com/linux/ubuntu/gpg | sudo gpg --dearmor -o /etc/apt/keyrings/docker.gpg
    sudo chmod a+r /etc/apt/keyrings/docker.gpg
    ```

2.  **Add the Docker Repository:**

    ```bash
    echo \
      "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.gpg] https://download.docker.com/linux/ubuntu \
      $(. /etc/os-release && echo "$VERSION_CODENAME") stable" | \
      sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
    ```

3.  **Install `containerd.io`:**

    ```bash
    # Update package lists to include the new Docker repo
    sudo apt-get update

    # Install containerd
    sudo apt-get install -y containerd.io
    ```

### 1.3. Configure `containerd`

This step is critical to avoid the `[ERROR CRI]` problem.

1.  **Generate the default `containerd` configuration:**
    *(This default config has the `cri` plugin enabled, which is what we need).*

    ```bash
    sudo mkdir -p /etc/containerd
    sudo containerd config default | sudo tee /etc/containerd/config.toml
    ```

2.  **Set `SystemdCgroup = true`:**
    This is required by `kubeadm`.

    ```bash
    sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerf/config.toml
    ```

3.  **Restart `containerd` to apply changes:**

    ```bash
    sudo systemctl restart containerd
    ```

### 1.4. Install Kubernetes Tools (`kubeadm`, `kubelet`, `kubectl`)

1.  **Install Dependencies:**

    ```bash
    sudo apt-get update
    sudo apt-get install -y apt-transport-https ca-certificates curl gpg
    ```

2.  **Add the Kubernetes Package Repository:**

    ```bash
    # Create the keyring directory
    sudo mkdir -p -m 755 /etc/apt/keyrings

    # Download the Kubernetes GPG key (using v1.30 as an example)
    curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

    # Add the Kubernetes apt repository
    echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
    ```

3.  **Install Tools and Hold Versions:**

    ```bash
    # Update apt package index again
    sudo apt-get update

    # Install all three tools
    sudo apt-get install -y kubelet kubeadm kubectl

    # Hold their versions to prevent unattended upgrades
    sudo apt-mark hold kubelet kubeadm kubectl
    ```

4.  **Enable the `kubelet` Service:**

    ```bash
    sudo systemctl enable --now kubelet
    ```

### 1.5. Initialize the Cluster

1.  **Run `kubeadm init`:**
    We use `--pod-network-cidr=10.244.0.0/16` for the Flannel CNI.

    ```bash
    sudo kubeadm init --pod-network-cidr=10.244.0.0/16
    ```

2.  **Save the Output:**
    When the command finishes, it will print a `kubeadm join` command (save this for later if you ever want to add nodes) and, more importantly, the `kubectl` config commands.

### 1.6. Configure `kubectl` for Your User

Run the commands that `kubeadm init` provided:

```bash
# Create the .kube directory
mkdir -p $HOME/.kube

# Copy the admin config file
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config

# Set the correct ownership
sudo chown $(id -u):$(id -g) $HOME/.kube/config
```

### 1.7. Install a CNI (Pod Network)

Install Flannel so your pods can communicate.

```bash
kubectl apply -f https://github.com/flannel-io/flannel/releases/latest/download/kube-flannel.yml
```

### 1.8. (Critical) Taint the Node to Allow Pods

By default, the control-plane node cannot run workloads. For a single-node cluster, you must remove this taint.

1.  **Find Your Node Name:**

    ```bash
    kubectl get nodes
    # NAME     STATUS   ROLES           AGE   VERSION
    # my-node  Ready    control-plane   5m    ...
    ```

2.  **Remove the Taint:** (Replace `<your-node-name>` with the name from the previous command).

    ```bash
    kubectl taint nodes <your-node-name> node-role.kubernetes.io/control-plane-
    ```

### 1.9. Verify the Cluster

Your cluster should now be fully functional.

```bash
# Node should be 'Ready'
kubectl get nodes -o wide

# All system pods should be 'Running'
kubectl get pods -A
```

-----

## Part 2: The "Vanilla" VMs (VM 2 & VM 3)

Run these steps on **both** of your remaining VMs (VM 2 and VM 3). These VMs will *only* have the `kubeadm` binary.

### 2.1. Install Prerequisites

```bash
# Update package index
sudo apt-get update

# Install dependencies
sudo apt-get install -y apt-transport-https ca-certificates curl gpg
```

### 2.2. Add the Kubernetes Repository

1.  **Create the keyring directory:**

    ```bash
    sudo mkdir -p -m 755 /etc/apt/keyrings
    ```

2.  **Download the Kubernetes GPG key:**

    ```bash
    curl -fsSL https://pkgs.k8s.io/core:/stable:/v1.30/deb/Release.key | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg
    ```

3.  **Add the Kubernetes apt repository:**

    ```bash
    echo 'deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/v1.30/deb/ /' | sudo tee /etc/apt/sources.list.d/kubernetes.list
    ```

### 2.3. Install `kubeadm` Only

1.  **Update package index:**

    ```bash
    sudo apt-get update
    ```

2.  **Install *only* the `kubeadm` package:**

    ```bash
    sudo apt-get install -y kubeadm
    ```

### 2.4. Verify "Vanilla" State

You can confirm that only `kubeadm` is installed.

1.  **Check for `kubeadm`:** (This should succeed)

    ```bash
    kubeadm version
    ```

2.  **Check for `kubelet`:** (This should fail or show "not found")

    ```bash
    systemctl status kubelet
    ```

3.  **Check for `containerd`:** (This should also fail or show "not found")

    ```bash
    systemctl status containerd
    ```