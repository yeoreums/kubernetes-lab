# Kubernetes Lab

Local Kubernetes environment built using Kind on Linux Mint.

## Environment

- OS: Linux Mint
- Container runtime: Docker
- Kubernetes: Kind
- kubectl: official binary

## Cluster

Cluster created locally:

kind create cluster --name k8s-lab

## Workloads

### Nginx Deployment

- Deployment with multiple replicas
- Service (NodePort)
- Accessed via port-forward

Commands used:

kubectl apply -f deployments/nginx-deployment.yaml
kubectl apply -f deployments/nginx-service.yaml

kubectl scale deployment nginx --replicas=4

kubectl port-forward service/nginx-service 8080:80

Then accessed at:
http://localhost:8080

## Purpose

This repository is used to practice:

- Kubernetes resource creation
- Deployment and scaling
- Service networking
- Local development workflow with Kind

This lab will be extended with additional workloads and configurations.
