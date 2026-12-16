# DGNV - Disaster Governance & NGO Volunteer Management Platform

**A Microservices-Based Disaster Management and Volunteer Coordination System for Sri Lanka**

## Project Overview

DGNV (Disaster Governance & NGO Volunteer Management Platform) is a web-based disaster management system designed to improve coordination between government authorities, citizens, and Non-Governmental Organizations (NGOs) during disaster situations in Sri Lanka.

The platform provides two interconnected subsystems:

- **Government Platform:** Enables citizens to submit disaster-related assistance requests and allows government officers and administrators to manage, monitor, and respond to those requests.
- **NGO Platform:** Enables NGOs to manage disaster assistance requests, coordinate volunteers, assign tasks, and support relief operations.

The two platforms communicate through an Integration Service, allowing government authorities and NGOs to coordinate disaster response activities through a centralized workflow.

The system follows a microservices architecture to improve modularity, maintainability, and independent service management.

## Key Features

### 1. Government Platform

**Citizen Management**

- Citizen registration and authentication.
- Citizen profile management.
- Submit disaster assistance requests.
- View and track submitted requests.
- Access volunteer-related information.

**Government Officer Management**

- Officer registration and management.
- Officer authentication.
- View assigned disaster requests.
- Review and process requests.
- Update request statuses.

**Admin Management**

- Administrative dashboard.
- Citizen management.
- Government officer management.
- Request monitoring.
- Reports and statistics.
- System settings.

### 2. NGO Platform

**NGO Management**

- NGO user registration and authentication.
- Secure login functionality.
- Profile management.

**Request Management**

- Receive disaster assistance requests.
- View and manage requests.
- Monitor request progress.
- Access request details.

**Volunteer Management**

- Volunteer registration and management.
- Volunteer information management.
- Volunteer coordination.

**Task Management**

- Manage disaster relief tasks.
- Assign tasks to volunteers.
- Track task progress.
- Manage volunteer assignments.

**Dashboard**

- Monitor NGO activities.
- View request statistics.
- Track volunteer and task information.

### 3. Government and NGO Integration

- Communication between Government and NGO platforms.
- Forward government disaster requests to NGOs.
- Receive and process NGO responses.
- Track request information across both platforms.
- Manage integration logs and request tracking.
- Handle volunteer assignment updates.

## System Architecture

The project follows a microservices-based architecture consisting of independent services.

### Government Microservices

| Microservice           | Responsibility                                          |
| ---------------------- | ------------------------------------------------------- |
| Discovery Service      | Service registration and discovery using Netflix Eureka |
| API Gateway            | Centralized API routing                                 |
| Authentication Service | User authentication and JWT-based security              |
| User Service           | Citizen and government officer management               |
| Request Service        | Disaster request management and monitoring              |
| Integration Service    | Communication between Government and NGO platforms      |

### NGO Microservices

| Microservice        | Responsibility                            |
| ------------------- | ----------------------------------------- |
| NGO Auth Service    | NGO authentication and account management |
| NGO Request Service | Disaster request and task management      |
| Volunteer Service   | Volunteer management and coordination     |

### Integration Service

The Integration Service acts as the communication layer between the Government and NGO platforms.

It uses REST API communication to exchange disaster request information, process NGO responses, and maintain request tracking records.

## Technologies Used

### Frontend Development

- React.js
- TypeScript
- Vite
- Bootstrap 5
- React Router
- Axios
- React Icons
- Framer Motion
- HTML5
- CSS3
- JavaScript

### Backend Development

- Java 21
- Spring Boot
- Spring Cloud
- Spring Security
- Spring Cloud Gateway
- Netflix Eureka
- Node.js
- Express.js
- REST APIs
- JWT Authentication

### Database

- MySQL
- Spring Data JPA
- Hibernate
- MySQL2

### DevOps, Code Quality & Development Tools

- Docker
- Docker Compose
- Jenkins
- SonarQube
- Maven
- Git
- GitHub
- Visual Studio Code

### Code Quality Analysis

**SonarQube** was used to perform static code analysis and evaluate the overall code quality of the project.

The analysis helps identify:

- Code Bugs
- Security Vulnerabilities
- Code Smells
- Maintainability Issues
- Code Quality Issues

SonarQube analysis was performed to assess the source code and identify areas that require improvement.


<img width="1280" height="720" alt="sonarqube" src="https://github.com/user-attachments/assets/031a6e7a-4eff-4cbb-bd76-3c8a7469fa6c" />


## Project Structure

```text
DGNV_PROJECT/
│
├── dgnv-government-platform/
│   │
│   ├── api-gateway/
│   ├── auth-service/
│   ├── discovery-service/
│   ├── request-service/
│   ├── user-service/
│   │
│   └── docker-compose.yml
│
├── dgnv-government-frontend-home-sri-lanka/
│   └── dgnv-government-frontend/
│
├── dgnv-integration-service/
│   └── dgnv-integration-service/
│
├── dgnv-ngo-auth-service/
│
├── dgnv-ngo-request-service/
│
├── dgnv-volunteer-service/
│
└── ngo-frontend/
```

## Architecture & Communication

The system uses the following communication technologies:

- **Netflix Eureka:** Service discovery and registration.
- **Spring Cloud Gateway:** Routes incoming requests to the appropriate government microservices.
- **REST APIs:** Enables communication between frontend applications and backend services.
- **JWT:** Supports token-based authentication.
- **Integration Service:** Facilitates communication between Government and NGO subsystems.
- **Docker Compose:** Defines and manages the containerized Government Platform services.

## API Gateway Routes

The Government API Gateway is configured to route requests to the relevant services.

| Route                 | Destination                                |
| --------------------- | ------------------------------------------ |
| `/auth/**`            | Authentication Service                     |
| `/citizens/**`        | User Service                               |
| `/officers/**`        | User Service                               |
| `/requests/**`        | Request Service                            |
| `/dashboard/**`       | Request Service                            |
| `/api/integration/**` | Integration Service (Docker configuration) |

## Getting Started

### Prerequisites

Install the following software before running the project:

- Java Development Kit (JDK) 21
- Node.js and npm
- MySQL Server
- Maven
- Docker Desktop
- Git

### 1. Clone the Repository

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

```bash
cd DGNV_PROJECT
```

### 2. Configure the Database

Install and start MySQL.

Create the databases required by the backend services:

- `auth_db`
- `dgnv_users`
- `dgnv_requests`
- `integration_db`

Configure database usernames, passwords, and connection URLs in the respective `application.properties` files and Node.js environment configurations.

Make sure the database credentials match your local MySQL configuration.

### 3. Run the Government Platform Using Docker

Navigate to the Government Platform directory:

```bash
cd dgnv-government-platform
```

Build and start the configured services:

```bash
docker compose up --build
```

To run the containers in the background:

```bash
docker compose up --build -d
```

To stop the containers:

```bash
docker compose down
```

The Government Platform Docker Compose configuration includes the discovery service, authentication service, user service, request service, integration service, API gateway, and Government frontend.

### 4. Run the Government Frontend Separately

Navigate to:

```bash
cd dgnv-government-frontend-home-sri-lanka/dgnv-government-frontend
```

Install dependencies:

```bash
npm install
```

Start the development server:

```bash
npm run dev
```

Create a production build:

```bash
npm run build
```

### 5. Run the NGO Backend Services

Each NGO backend service can be started independently.

**NGO Authentication Service**

```bash
cd dgnv-ngo-auth-service
npm install
npm run dev
```

**NGO Request Service**

```bash
cd dgnv-ngo-request-service
npm install
npm run dev
```

**Volunteer Service**

```bash
cd dgnv-volunteer-service
npm install
npm run dev
```

Configure the required `.env` files and MySQL database connections before starting these services.

### 6. Access the NGO Frontend

Open `ngo-frontend/login.html` in a browser or serve the `ngo-frontend` directory using a local web server.

Ensure that the frontend API configuration points to the correct running backend service URLs.

## Default Development Ports

| Service                      | Port |
| ---------------------------- | ---: |
| Eureka Discovery Service     | 8761 |
| Authentication Service       | 6001 |
| User Service                 | 6002 |
| Request Service              | 6003 |
| API Gateway                  | 9095 |
| Integration Service          | 9100 |
| NGO Auth Service             | 9201 |
| Volunteer Service            | 9202 |
| NGO Request Service          | 9203 |
| Government Frontend (Docker) | 5173 |

*Ports are based on the project's current configurations. Actual availability depends on your local environment.*

## Security

The project implements authentication and security mechanisms, including:

- JWT-based authentication.
- Spring Security.
- Role-based access structure.
- Password hashing in the NGO authentication service.
- Protected backend API endpoints.

## Project Objectives

- Improve communication between government authorities and NGOs during disaster situations.
- Provide a centralized approach to disaster assistance request management.
- Support efficient volunteer coordination and task assignment.
- Improve transparency in disaster response operations.
- Demonstrate the practical implementation of microservices architecture.
- Apply modern software engineering and DevOps technologies.

## Future Improvements

- Real-time notifications for disaster-related updates.
- Advanced disaster monitoring and analytics.
- Geographical visualization of disaster locations.
- Mobile application integration.
- Enhanced reporting and performance analytics.

## Project Information

**Project Name:** DGNV - Disaster Governance & NGO Volunteer Management Platform

**Project Type:** Full-Stack Web Application

**Architecture:** Microservices Architecture

**Domain:** Disaster Management and Volunteer Coordination

**Country:** Sri Lanka

**Version:** 1.0

**DGNV - Connecting Government, NGOs, and Volunteers for Better Disaster Response.**
