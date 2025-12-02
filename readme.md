AWS DevOps Project — Flask App Deployment using ECR, ECS Fargate, ALB & Route53

This project demonstrates a complete DevOps deployment pipeline using core AWS services.
A Python Flask application is containerized using Docker, stored in Amazon ECR, deployed with Amazon ECS Fargate, publicly accessed via an Application Load Balancer (ALB), and mapped with Route 53 DNS.

Developer → GitHub → EC2 (Docker Build)
        → Amazon ECR → Amazon ECS (Fargate)
        → Application Load Balancer
        → Route 53 Custom Domain

AWS Services Used
Service	Purpose
EC2	Build & push Docker image
ECR	Container registry to store app image
ECS Fargate	Serverless container deployment
Task Definition	Container runtime blueprint
Target Group	Health check & routing
Application Load Balancer (ALB)	Public access to app
Route 53	Custom DNS domain
IAM	Roles & permiss


Docker Commands Used
Build image:
docker build -t 1devopsproject .

Tag:
docker tag 1devopsproject:latest <ECR_URI>:latest

Login:
aws ecr get-login-password --region us-east-2 \
| docker login --username AWS --password-stdin <ECR_URI>

Push:
docker push <ECR_URI>:latest

ECS Fargate Deployment Steps
1. Create Task Definition

Launch Type: Fargate

Image: <ECR_URI>:latest

Port Mapping: 5000

Memory/CPU: 1GB / 0.5 vCPU

2. Create ECS Cluster
3. Create Service

Service Type: Fargate

Desired Tasks: 1

Connect to ALB

Select Target Group (Port 5000)

🌐 Application Load Balancer

Listener: HTTP (80) → Forward to Target Group

Health check: / (port 5000)

🌍 Route 53 Setup

Create DNS A Record:

myapp.yoursite.com


 Route to ALB

Project Files
app.py
Dockerfile
requirements.txt
README.md

🎯 Project Output

The deployed application displays:

Hello from your DevOps Project on AWS!


Accessible through:

ALB DNS
OR

Custom Domain (Route 53)

 Author

Syam Prasad
AWS | DevOps | Docker | ECS | Cloud Engineer

 Your GitHub project is now 100% professional.
 NEXT STEP:

Tell me your GitHub repo link, and I will:

✔ Review your repo
✔ Suggest improvements
✔ Help you write a LinkedIn post
✔ Help you add this project to your resume

Just reply:

Here is my GitHub link: https://github.com/syam82281
