# AWS Event-Driven Serverless Platform

## Overview
This repository demonstrates a **production-oriented, event-driven serverless platform** built on AWS.  
It showcases how to design, deploy, and operate **AWS Lambda–based services** using asynchronous messaging to achieve scalability, reliability, and operational simplicity.

The architecture and patterns are inspired by real-world AWS serverless microservice implementations (including publicly available AWS reference architectures), but the design, implementation, and tradeoffs are intentionally scoped and opinionated.

---

## Architecture
The platform follows a **decoupled, event-driven design** where synchronous request handling is separated from asynchronous processing.

Client
↓
API Gateway
↓
Lambda (Ingress)
↓
SQS Queue
↓
Lambda (Worker)
↓
DynamoDB


### Flow Summary
1. A client sends a request through API Gateway.
2. The ingress Lambda performs validation and lightweight orchestration.
3. The request is published to an SQS queue for asynchronous processing.
4. A worker Lambda consumes messages from the queue.
5. Processed results are persisted to DynamoDB.

---

## AWS Services Used
- **AWS Lambda** – serverless compute (Node.js / TypeScript)
- **Amazon API Gateway** – HTTP interface
- **Amazon SQS** – asynchronous messaging and buffering
- **Amazon DynamoDB** – scalable NoSQL persistence
- **Amazon CloudWatch** – logs, metrics, and alarms
- **AWS IAM** – least-privilege access control

---

## Key Design Decisions

### Asynchronous Processing
SQS is used to decouple request ingestion from downstream processing, allowing the system to:
- absorb traffic spikes
- isolate failures
- retry safely without impacting clients
- scale independently per workload

### Idempotency
Worker Lambdas are designed to be **idempotent**, ensuring safe retries and protection against duplicate message delivery.

### Error Handling & Reliability
- Built-in SQS retry behavior is leveraged for transient failures
- Dead-letter queues (DLQs) capture poison messages
- Structured logging enables traceability and faster debugging

### Simplicity Over Over-Engineering
This project intentionally avoids:
- UI components
- complex authentication flows
- excessive service fragmentation

The goal is to clearly demonstrate **core architectural patterns** and operational maturity.

---

## Infrastructure as Code
All infrastructure is defined using **Terraform**, following best practices such as:
- environment isolation
- parameterized configuration
- least-privilege IAM policies
- repeatable deployments

Terraform module patterns are inspired by widely adopted community modules (e.g., terraform-aws-modules).

---

## CI/CD
A minimal CI/CD approach is used to:
- validate infrastructure changes
- package Lambda artifacts
- deploy safely and consistently

The focus is on **correctness and reliability**, not pipeline complexity.

---

## Observability
The platform includes:
- structured application logs
- CloudWatch metrics
- basic alarms for failure scenarios

This provides sufficient signal for operational insight without unnecessary noise.

---

## Local Development
- Node.js runtime for Lambda development
- Local testing using mocked AWS services
- Environment configuration via variables or parameter store

---

## Tradeoffs & Limitations
- Single-region deployment
- No multi-tenant isolation
- Simplified domain logic

These tradeoffs are intentional to keep the project focused on **architecture and reliability**, not feature breadth.

---

## Future Improvements
- Distributed tracing (AWS X-Ray)
- Event schema versioning
- Canary deployments for Lambda
- Enhanced CI/CD automation

---

## Why This Project Exists
This repository reflects how I approach building **reliable, scalable, event-driven systems** in production:
- strong architectural boundaries
- operational awareness
- pragmatic tradeoffs
- clear documentation

It represents a distilled version of patterns I’ve applied in real-world AWS serverless environments.

---

### Interview-ready summary
> “This project demonstrates how I design and operate event-driven serverless systems using AWS Lambda, SQS, and DynamoDB, focusing on reliability, scalability, and operational simplicity.”
