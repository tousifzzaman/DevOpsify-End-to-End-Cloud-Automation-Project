# WanderTrack – Cloud-Native Travel Blog Platform 🚀🌍

**WanderTrack** is a robust, cloud-native MERN stack application designed to showcase DevOps best practices, CI/CD pipelines, and modern microservices architecture. This project focuses on implementing enterprise-grade deployment workflows using Kubernetes (EKS), Jenkins, ArgoCD, and advanced monitoring tools like Prometheus and Grafana.

---

## 🌐 Project Highlights
- End-to-end CI/CD using **Jenkins**, **SonarQube**, **Trivy**, and **Docker**
- Deployment using **ArgoCD** on **AWS EKS** cluster
- Full DevSecOps pipeline with quality gates and scanning tools
- Infrastructure as Code using **Terraform** and **Helm**
- Application Monitoring with **Prometheus & Grafana**

---

## 📦 Tech Stack
- **Frontend:** React.js
- **Backend:** Node.js (Express), MongoDB
- **CI/CD Tools:** Jenkins, GitHub Actions
- **Security Tools:** SonarQube, Trivy, OWASP
- **Containerization & Orchestration:** Docker, Kubernetes (EKS), ArgoCD
- **Monitoring:** Prometheus, Grafana
- **Cloud:** AWS (EKS, EC2, IAM)

---

## 🔁 CI/CD Pipeline Overview
- Automated build, test, scan, and deploy flow
- Separate pipelines for **CI (build/test)** and **CD (release/deploy)**
- Integration with ArgoCD for real-time GitOps-based deployment

---

## 📷 UI & Architecture Snapshots
- ![CI/CD Pipeline](#)
- ![ArgoCD Setup](#)
- ![EKS Cluster Diagram](#)

---

## 🧭 How to Use This Repository
- This repo is structured for **learning** and **real-world practice**
- Follow the **README.md** sections below to:
  - Set up Jenkins master & agent
  - Deploy EKS with eksctl and kubectl
  - Configure ArgoCD and Helm Charts
  - Trigger pipeline deployments with notifications

---

## 🔧 Tool Installation

| Tool                | Installation Guide                                       |
|---------------------|-----------------------------------------------------------|
| Jenkins Master      | [Install Jenkins](#Jenkins)                              |
| EKS & eksctl        | [Install eksctl](#EKS)                                   |
| ArgoCD              | [Install ArgoCD](#Argo)                                  |
| Jenkins Worker Node | [Setup Worker Node](#Jenkins-worker)                    |
| OWASP Dependency    | [Install OWASP](#Owasp)                                  |
| SonarQube           | [Install SonarQube](#Sonar)                              |
| Trivy Scanner       | [Install Trivy](#Trivy)                                  |
| Monitoring Stack    | [Prometheus & Grafana](#Monitor)                         |
| Mail Notifications  | [Email Setup](#Mail)                                     |
| Clean Up            | [Delete Cluster](#Clean)                                 |

---

## 📌 Deployment Region
> This project is deployed in **AWS us-west-1 (North California)** region. You can modify region-specific values in the configuration files as per your availability zone.

---

## 📂 Project Structure
- `frontend/` – React.js client application
- `backend/` – Node.js API services
- `kubernetes/` – K8s manifests
- `terraform/` – IaC setup for EKS
- `automations/` – Shell scripts & pipeline jobs

---

## ✅ Final Outcome
Once all configurations are complete:
- Code pushed to GitHub auto-triggers Jenkins pipelines
- CI performs linting, testing, image build, vulnerability scan
- CD pushes image and triggers ArgoCD deployment
- Monitoring and notifications alert on job success/failures

---

> This project is not just a template — it’s a real-world DevOps lab designed for engineers to **practice**, **experiment**, and **deploy** with confidence.

---

🛠 **Ready to Deploy?** Jump into the setup instructions starting from [here](#Jenkins) →
