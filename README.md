# Terraform Docker Container

## Objective
Provision a local Docker container using Terraform.

## Tools Used
- Terraform
- Docker Desktop

## Steps Performed
1. Installed Docker Desktop.
2. Installed Terraform.
3. Created a `main.tf` file using the Docker provider.
4. Ran `terraform init`.
5. Checked the execution plan using `terraform plan`.
6. Created the Docker container using `terraform apply`.
7. Verified the container using `docker ps`.
8. Verified Terraform state using `terraform state list`.
9. Destroyed the infrastructure using `terraform destroy`.

## Outcome
Successfully provisioned and managed a Docker container using Infrastructure as Code (IaC) using Terraform.