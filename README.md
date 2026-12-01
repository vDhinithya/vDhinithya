<div align="center">

  <!-- TOP WAVING BANNER -->
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0e7490,50:1e1b4b,100:6b21a8&height=170&section=header&animation=fadeIn" width="100%" alt="Top wave header" />

  <!-- TYPING SVG -->
  <img src="https://readme-typing-svg.herokuapp.com?font=Fira+Code&weight=600&size=22&pause=1000&color=38BDF8&center=true&vCenter=true&width=800&lines=Dhinithya+Verma+%3A%3A+Backend+Engineer;Java+%7C+Spring+Boot+%7C+Microservices;Event-Driven+Systems+%7C+Distributed+Systems" alt="Typing SVG" />

  <!-- YOUR BANNER IMAGE -->
  <img src="https://github.com/Anmol-Baranwal/Cool-GIFs-For-GitHub/assets/74038190/0c7eb6ed-663b-4ce4-bfbd-18239a38ba1b" width="500" alt="Backend banner" />

  <br/>

  <!-- BADGES -->
  <a href="https://www.linkedin.com/in/dhinithya-verma-b72060329/">
    <img src="https://img.shields.io/badge/LinkedIn-Connect-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn"/>
  </a>
  <a href="mailto:dhinthya12@gmail.com">
    <img src="https://img.shields.io/badge/Email-dhinthya12@gmail.com-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email"/>
  </a>

  <br/><br/>

</div>

<br/>

##  About Me

Backend Engineer and MCA student at **IIPS DAVV**, focused on building backend systems with **Java, Spring Boot, microservices, and event-driven architectures**.

I enjoy working beyond traditional CRUD applications—designing secure APIs, asynchronous workflows, distributed services, observability pipelines, and data-intensive backend systems.

My primary engineering interests include **backend architecture, distributed systems, system design, security, and developer infrastructure**.

---

## 🛠️ Technical Stack

### Backend & Security

![Java](https://img.shields.io/badge/Java_21-ED8B00?style=flat-square\&logo=openjdk\&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot_3-6DB33F?style=flat-square\&logo=spring-boot\&logoColor=white)
![Spring Security](https://img.shields.io/badge/Spring_Security-6DB33F?style=flat-square\&logo=spring-security\&logoColor=white)
![Keycloak](https://img.shields.io/badge/Keycloak-add8e6?style=flat-square\&logo=keycloak\&logoColor=black)
![Maven](https://img.shields.io/badge/Maven-C71A36?style=flat-square\&logo=apache-maven\&logoColor=white)

### Distributed & Event-Driven Systems

![Apache Kafka](https://img.shields.io/badge/Apache_Kafka-231F20?style=flat-square\&logo=apache-kafka\&logoColor=white)
![RabbitMQ](https://img.shields.io/badge/RabbitMQ-FF6600?style=flat-square\&logo=rabbitmq\&logoColor=white)
![Microservices](https://img.shields.io/badge/Microservices-black?style=flat-square)
![Zipkin](https://img.shields.io/badge/Zipkin-orange?style=flat-square\&logo=zipkin\&logoColor=white)

### Data, Infrastructure & Tools

![MongoDB](https://img.shields.io/badge/MongoDB-47A248?style=flat-square\&logo=mongodb\&logoColor=white)
![Elasticsearch](https://img.shields.io/badge/Elasticsearch-005571?style=flat-square\&logo=elasticsearch\&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square\&logo=docker\&logoColor=white)
![Git](https://img.shields.io/badge/Git-F05032?style=flat-square\&logo=git\&logoColor=white)
![Postman](https://img.shields.io/badge/Postman-FF6C37?style=flat-square\&logo=postman\&logoColor=white)

---

## ⚙️ Engineering Focus

* **Backend Development** — RESTful APIs, modular Spring Boot applications, validation, exception handling
* **Security** — JWT authentication, RBAC, Spring Security, Keycloak, OTP-based workflows
* **Microservices** — Service decomposition, inter-service communication, centralized authentication
* **Event-Driven Architecture** — Kafka and RabbitMQ for asynchronous and decoupled processing
* **Distributed Systems** — Request tracing, event pipelines, service boundaries, fault isolation
* **Data Engineering** — MongoDB schema design, indexing, pagination, Elasticsearch-based search
* **Observability** — Centralized logging, distributed tracing, TraceID/SpanID correlation
* **AI Integration** — Integrating LLM capabilities into backend workflows

---

#  Featured Engineering Projects

##  DOCore — Distributed Observability & Log Aggregation

**Role:** Backend Engineer
**Tech:** `Java` `Spring Boot` `Kafka` `Elasticsearch` `Zipkin`

DOCore is a distributed observability platform designed to collect, transport, index, and query logs from multiple services while providing distributed request tracing.

### Architecture

```mermaid
flowchart LR
    A[Microservices] --> B[DOCore Java SDK]
    B --> C[Kafka]
    C --> D[Log Processing]
    D --> E[(Elasticsearch)]

    A -.-> F[Zipkin]
    F --> G[Distributed Tracing]

    style A fill:#f5f5f5,stroke:#333
    style B fill:#e8f4fd,stroke:#2E86C1
    style C fill:#f5f5f5,stroke:#333
    style D fill:#f5f5f5,stroke:#333
    style E fill:#e8f5e9,stroke:#2E7D32
    style F fill:#fff3e0,stroke:#EF6C00
    style G fill:#fff3e0,stroke:#EF6C00
```
```mermaid
flowchart TB
    subgraph Services["Application Services"]
        A[Service A]
        B[Service B]
        C[Service C]
    end

    subgraph DOCore["DOCore"]
        SDK[DOCore Java SDK]
        K[Apache Kafka]
        P[Log Processing]
        ES[Elasticsearch]
    end

    subgraph Tracing["Distributed Tracing"]
        Z[Zipkin]
    end

    A --> SDK
    B --> SDK
    C --> SDK

    SDK --> K
    K --> P
    P --> ES

    A -.-> Z
    B -.-> Z
    C -.-> Z
```

###  Engineering Work

* Designed an **event-driven log ingestion pipeline** using Apache Kafka to decouple log producers from downstream processing.
* Integrated **Elasticsearch** for indexing and querying structured application logs.
* Implemented **distributed tracing** with Zipkin using `TraceID` and `SpanID` correlation across service boundaries.
* Designed the system around independently scalable ingestion and processing components.
* Built a **Java SDK** to simplify integration of DOCore with backend services.
* Currently testing and refining the SDK integration and overall platform workflow.

🔗 **Repository:** [DOCore](https://github.com/vDhinithya/DOCore)

---

##  FitPilot — AI-Powered Fitness Microservices

**Role:** Backend Engineer
**Tech:** `Spring Boot` `RabbitMQ` `Keycloak` `Gemini AI`

FitPilot is a modular fitness platform that uses microservices and asynchronous processing to provide AI-powered workout insights.

### Architecture
```mermaid
flowchart TB
    A[Client] --> B[Backend Services]

    B --> C[Auth Service]
    B --> D[Workout Service]
    B --> E[Analytics Service]

    C --> F[Keycloak]

    D --> G[RabbitMQ]
    E --> G

    G --> H[AI Processing]
    H --> I[Gemini API]
```
### 🔍 Engineering Work

* Decomposed the application into independent backend services around authentication, workouts, and analytics.
* Used **RabbitMQ** to introduce asynchronous processing and decouple AI workloads from user-facing APIs.
* Integrated **Google Gemini** for AI-powered workout analysis and personalized insights.
* Centralized authentication and identity management using **Keycloak**.
* Designed service boundaries to keep domain responsibilities isolated.

🔗 **Repository:** [FitPilot](https://github.com/vDhinithya/FitPilot)

---

##  Job For Real — Job Portal Backend

**Role:** Backend Engineer
**Tech:** `Java 21` `Spring Boot` `Spring Security` `MongoDB` `Docker`

A scalable job portal backend supporting applicants, employers, and administrators through secure REST APIs and role-specific workflows.

###  Engineering Work

* Developed **20+ RESTful APIs** covering user management, job postings, applications, profiles, notifications, and administrative workflows.
* Implemented **Spring Security with JWT authentication and RBAC** across three roles: `APPLICANT`, `EMPLOYER`, and `ADMIN`.
* Added **BCrypt password hashing**, OTP-based email verification, and password recovery workflows.
* Designed MongoDB collections and access patterns for read-heavy operations.
* Implemented pagination and indexing for efficient data retrieval.
* Followed a layered architecture separating **Controller → Service → Repository** responsibilities.
* Containerized the backend using Docker for reproducible deployment.

🔗 **Repository:** [Job For Real](https://github.com/vDhinithya/JobforReal)

---

##  Journal App — Secure Personal Journal

**Role:** Backend Engineer
**Tech:** `Spring Boot` `MongoDB` `Spring Security` `REST API`

A secure REST backend for personal journaling with authenticated access and protected user data.

###  Engineering Work

* Implemented JWT-based authentication and authorization.
* Protected user-specific resources through Spring Security.
* Designed RESTful APIs with validation and centralized exception handling.
* Used MongoDB for persistence and document-oriented data management.
* Applied transactional boundaries where atomic multi-operation workflows were required.

🔗 **Repository:** [Journal App](https://github.com/vDhinithya/Journal_App)

---

#  Current Work

### DOCore Java SDK

Building a reusable **Java SDK for DOCore** to simplify integration between backend services and the observability platform.

The SDK is currently undergoing **testing and refinement**, with the goal of making DOCore integration require minimal application-side configuration.

---

# 🧠 What I Bring

* **Backend Engineering:** Java, Spring Boot, REST APIs, modular service design
* **System Design:** Microservices, event-driven architecture, asynchronous processing
* **Security:** JWT, Spring Security, RBAC, Keycloak, secure authentication workflows
* **Distributed Systems:** Kafka, RabbitMQ, distributed tracing, centralized logging
* **Data:** MongoDB, Elasticsearch, indexing, pagination, data-access design
* **AI Integration:** Building backend workflows around LLM-based capabilities
* **Engineering Mindset:** Focus on clean architecture, maintainability, observability, and practical system design

---

# 📈 GitHub

<div align="center">

<img src="https://github-readme-streak-stats.herokuapp.com?user=vDhinithya&theme=tokyonight&hide_border=true&background=0d1117&ring=A78BFA&fire=A78BFA&currStreakLabel=A78BFA&sideLabels=c9d1d9&currStreakNum=ffffff&sideNums=ffffff&dates=8b949e" alt="GitHub Streak"/>

<img src="https://github-readme-activity-graph.vercel.app/graph?username=vDhinithya&bg_color=0D1117&color=58A6FF&line=58A6FF&point=FFFFFF&area=true&hide_border=true" alt="GitHub Activity"/>

</div>

---

# 🤝 Let's Connect

Open to **Backend Engineer / Software Developer** opportunities focused on Java, Spring Boot, microservices, distributed systems, and backend infrastructure.

📧 **Email:** [dhinthya12@gmail.com](mailto:dhinthya12@gmail.com)
🔗 **LinkedIn:** [Dhinithya Verma](https://www.linkedin.com/in/dhinithya-verma-b72060329/)

<div align="center">

### Building backend systems, one service at a time. 🚀

  <!-- BOTTOM WAVING BANNER -->
  <img src="https://capsule-render.vercel.app/api?type=waving&color=0:0e7490,50:1e1b4b,100:6b21a8&height=140&section=footer&animation=fadeIn" width="100%" alt="Bottom wave footer" />
</div>
