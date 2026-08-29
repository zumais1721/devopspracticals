\# AWS EC2 Web Server Deployment



\## Project Overview



This project demonstrates the deployment of a simple web application on an AWS EC2 virtual machine running Ubuntu Linux.



I configured Nginx as the web server and deployed a custom HTML/CSS webpage that is accessible through the internet.



\## Architecture



Windows PC

↓

SSH

↓

AWS EC2

↓

Ubuntu Linux

↓

Nginx

↓

HTML/CSS Website



\## Technologies Used



\- AWS EC2

\- Ubuntu Linux 26.04 LTS

\- Nginx

\- SSH

\- HTML

\- CSS

\- Git

\- GitHub



\## What I Did



1\. Created an AWS EC2 instance using Ubuntu Linux.

2\. Created an SSH key pair for secure server access.

3\. Configured an AWS security group.

4\. Restricted SSH access to my IP address.

5\. Allowed HTTP traffic for the web server.

6\. Connected to the EC2 instance using SSH.

7\. Updated the Ubuntu package repository.

8\. Installed Nginx.

9\. Verified that Nginx was running.

10\. Created a custom HTML/CSS webpage.

11\. Deployed the webpage to the Nginx web directory.

12\. Tested the website through the EC2 public IP address.

13\. Used Git to version-control the project.

14\. Pushed the project to GitHub.



\## Security Configuration



The EC2 security group was configured to:



\- Allow SSH (port 22) from my IP address only.

\- Allow HTTP (port 80) from the internet.

\- HTTPS was not enabled for this initial project.



\## Skills Demonstrated



This project helped me practise:



\- Cloud infrastructure deployment

\- Linux command-line administration

\- SSH authentication

\- Linux file permissions

\- Package management using `apt`

\- Nginx installation and management

\- Web server configuration

\- AWS security groups

\- Git version control

\- GitHub repository management



\## What I Learned



Through this project I gained practical experience deploying and managing a Linux web server in AWS.



I also learned how SSH keys work, how AWS security groups control network access, how Linux permissions affect files, and how to use Git to track and publish project work.



\## Project Status



Successfully deployed.



\## Deployment Screenshot



!\[Live website deployed on AWS EC2](screenshots/deployment-screenshot.png)



