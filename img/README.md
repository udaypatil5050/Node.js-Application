# Node.js Application Deployed in AWS EC2 Server

---

# Project Overview

This project demonstrates deployment of a Node.js application on an AWS EC2 server using a Linux environment. The application is hosted on a cloud server and configured to run successfully through AWS infrastructure.

The project includes:

- Launching an EC2 instance
- Connecting to the server using SSH
- Installing Node.js and dependencies
- Uploading application files
- Running the application
- Configuring security groups
- Accessing the application using a public IP address

---

# Architecture Diagram

![Architecture Diagram]()![alt text](arc-1.png)

---

# Technologies Used

- Node.js
- Express.js
- AWS EC2
- Linux (Ubuntu)
- Git
- SSH

---

# Git Repository Clone

Clone the repository using:

```bash
git clone https://github.com/your-username/project-name.git
```

Move to project directory:

```bash
cd project-name
```

---

# Implementation Steps

## Step 1: Launch EC2 Instance

- Login to AWS Console
- Open EC2 Dashboard
- Click Launch Instance
- Select Ubuntu/Amazon Linux AMI
- Select instance type
- Create Key Pair
- Configure Security Group
- Allow the following ports:

```text
SSH      : 22
HTTP     : 80
Custom   : 3000
```

![EC2 Instance](img/ec2.png)

![Security Group](img/sg.png)

---

## Step 2: Connect to EC2 Instance

```bash
ssh -i your-key.pem ubuntu@your-public-ip
```

---

## Step 3: Update Packages

```bash
sudo apt update
sudo apt upgrade -y
```

---

## Step 4: Install Node.js and npm

```bash
sudo apt install nodejs -y
sudo apt install npm -y
```

Verify installation:

```bash
node -v
npm -v
```

![Node Installation](img/node.png)

---

## Step 5: Clone Project Repository

```bash
git clone https://github.com/your-username/project-name.git
```

Move into project folder:

```bash
cd project-name
```

---

## Step 6: Install Dependencies

```bash
npm install
```

---

## Step 7: Run Application

```bash
node app.js
```

or

```bash
npm start
```

---

## Step 8: Access Application

Open browser:

```bash
http://your-public-ip:3000
```

---

# Project Screenshots

## EC2 Instance

![EC2 Instance](img/ec2.png)

---

## SSH Connection

![SSH Connection](img/ssh-terminal.png)

---

## Node.js Installation

![Node Installation](img/node.png)

---

## Running Application

![Application Output](img/output.png)

---

# Project Structure

```bash
project-folder/
│
├── img/
│   ├── architecture-diagram.png
│   ├── ec2.png
│   ├── sg.png
│   ├── ssh-terminal.png
│   ├── node.png
│   └── output.png
│
├── node_modules/
├── public/
├── routes/
├── package.json
├── package-lock.json
├── app.js
└── README.md
```

---

# Features

- Cloud deployment using AWS EC2
- Node.js application hosting
- Secure SSH access
- Public access using server IP
- Easy scalability
- Linux server management

---

# Future Enhancements

- Configure domain name
- Setup Nginx reverse proxy
- SSL certificate implementation
- Configure PM2 process manager
- Setup CI/CD pipeline

---

# Author

**Uday Patil**

GitHub: https://github.com/your-github-username

---

# Conclusion

Successfully deployed a Node.js application on AWS EC2 and configured it for cloud accessibility.