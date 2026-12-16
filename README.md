# Containerized Web Application Using Docker

## Project Overview
This project demonstrates how to containerize a static web application using Docker and Nginx.

## Technologies Used
- Docker
- Nginx
- HTML
- Linux
- Git and GitHub

## Project Implementation
1. Created a static HTML website.
2. Created a Dockerfile using the Nginx base image.
3. Built a custom Docker image.
4. Created and deployed a Docker container.
5. Configured host-to-container port mapping.
6. Tested the website using a browser.
7. Pushed the Docker image to Docker Hub.

## Docker Commands

### Build Image
```bash
docker build -t docker-web-app:v1 .
```

### Run Container
```bash
docker run -d --name my-web-container -p 8080:80 docker-web-app:v1
```

### Check Containers
```bash
docker ps
```

### Stop Container
```bash
docker stop my-web-container
```

### Remove Container
```bash
docker rm my-web-container
```

## Access Application
```text
http://localhost:8080
```

## Learning Outcomes
- Understanding Docker images and containers.
- Writing Dockerfiles.
- Building custom Docker images.
- Running Nginx inside containers.
- Configuring Docker port mapping.
- Publishing images to Docker Hub.
