# aks-pv-pvc-azure-file-share

# AKS Persistent Storage using Azure File Share

## 📌 Project Overview

This project demonstrates how to configure persistent storage in Azure Kubernetes Service (AKS) using Azure File Share.

The application stores data on Azure File Share through Kubernetes Persistent Volumes (PV) and Persistent Volume Claims (PVC), ensuring data persists even if the Pod is recreated.

---

## 🏗️ Architecture

Azure Storage Account
        │
        ▼
Azure File Share
        │
        ▼
Kubernetes Secret
        │
        ▼
PersistentVolume (PV)
        │
        ▼
PersistentVolumeClaim (PVC)
        │
        ▼
Pod
        │
        ▼
Application (Port Forward)

---

## 🚀 Resources Created

- Azure Storage Account
- Azure File Share
- AKS Cluster
- Kubernetes Secret
- Persistent Volume (PV)
- Persistent Volume Claim (PVC)
- Pod

---

## 📂 Repository Structure

```
.
├── secret.yaml
├── pv.yaml
├── pvc.yaml
├── pod.yaml
└── README.md
```

---

## ⚙️ Deployment Steps

### 1. Create Secret

```bash
kubectl apply -f secret.yaml
```

### 2. Create Persistent Volume

```bash
kubectl apply -f pv.yaml
```

### 3. Create Persistent Volume Claim

```bash
kubectl apply -f pvc.yaml
```

### 4. Deploy Pod

```bash
kubectl apply -f pod.yaml
```

### 5. Verify Resources

```bash
kubectl get pv
kubectl get pvc
kubectl get pods
```

### 6. Access the Application

```bash
kubectl port-forward pod/<pod-name> 8080:80
```

---

## 📸 Expected Output

- PV Status: Bound ✅
- PVC Status: Bound ✅
- Pod Status: Running ✅
- Application accessible using Port Forward ✅

---

## 📚 Key Learnings

- Azure File Share integration with AKS
- Kubernetes Secrets
- Persistent Volume (PV)
- Persistent Volume Claim (PVC)
- Volume Mounts
- Persistent Storage in Kubernetes
- Port Forwarding

---

## ⚠️ Note

This repository uses placeholder values for the Azure Storage Account credentials.

Replace the values in `secret.yaml` with your own credentials before deployment.

Never commit real secrets or access keys to GitHub.

---

## 🛠️ Technologies Used

- Microsoft Azure
- Azure Kubernetes Service (AKS)
- Azure Storage Account
- Azure File Share
- Kubernetes
- kubectl

---

## 👨‍💻 Author

**Sushil Sharma**

If you found this project helpful, feel free to ⭐ this repository.
