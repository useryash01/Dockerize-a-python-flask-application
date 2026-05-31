# Dockerized Python Flask Application

A simple Python Flask web application containerized using Docker. This project demonstrates how to package an application into a portable Docker image and run it consistently across different environments.

## Tech Stack

* Python 3.10
* Flask
* Docker

## Project Structure

```text
.
├── app.py
├── Dockerfile
├── requirements.txt
├── demo_project.sh
└── README.md
```

## Build Docker Image

```bash
docker build -t my-flask-app .
```

## Run Container

```bash
docker run -d -p 5000:5000 --name flask-app my-flask-app
```

## Verify Application

Open your browser:

```text
http://localhost:5000
```

Or use:

```bash
curl localhost:5000
```

Expected Output:

```text
Hello from Flask inside Docker!
```

## Key Concepts Demonstrated

* Docker Image Creation
* Docker Container Execution
* Port Mapping
* Python Application Containerization
* Dockerfile Best Practices

## Author

Yash Mayekar

