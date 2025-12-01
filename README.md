# GitOps Repository - Student Banking App

This repository contains Kubernetes manifests for the Student Banking Microservices Application.

## Repository Information
- **Author:** Vandana Bhangu
- **GitHub:** [vandana0100](https://github.com/vandana0100)
- **Main Application Repository:** [student-banking-app](https://github.com/vandana0100/student-banking-app)

## Contents

This GitOps repository contains all Kubernetes deployment configurations:

- **Backend Service:** Python/Flask microservice
- **Transactions Service:** Node.js/Express microservice  
- **Student Portfolio:** Frontend static files
- **MongoDB:** Database StatefulSet
- **NGINX:** Reverse proxy and ingress
- **HPA (Horizontal Pod Autoscaler):** Auto-scaling configurations
- **Services:** Kubernetes service definitions
- **Secrets:** Application secrets configuration
- **ConfigMaps:** NGINX configuration

## Usage

These manifests are designed to be used with GitOps tools like ArgoCD or Flux for automated deployment and synchronization.

## Image References

All container images are hosted on GitHub Container Registry (GHCR):
- `ghcr.io/vandana0100/student-banking-app-backend:latest`
- `ghcr.io/vandana0100/student-banking-app-transactions:latest`
- `ghcr.io/vandana0100/student-banking-app-studentportfolio:latest`

