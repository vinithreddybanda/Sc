# 20ADE12

# SERVERLESS COMPUTING

## UNIT-II: Serverless and Event-Driven Collision (Enlarged Explanation)

---

## Event-Driven Computation and Serverless Collision

Event-driven computation is a modern architectural pattern where actions are triggered in response to events. This approach is foundational to serverless computing, as it enables:
- **Loose coupling:** Services interact through events, not direct calls.
- **On-demand execution:** Functions run only when triggered, saving resources and cost.

### Event-Driven Architecture Components
- **Event Producers:** Generate events (e.g., S3 bucket upload triggers, IoT sensors, user actions).
- **Event Ingestion:** Middleware or services (like AWS EventBridge, SNS) that collect and route events.
- **Event Consumers:** Services or functions that process events (e.g., Lambda functions, SQS queues).

#### Example
- An image upload to S3 (producer) triggers a Lambda function (consumer) to process the image. The S3 bucket does not know or care which Lambda functions will process the event, and multiple consumers can independently process the same event.

### Key Principles
- **Producers Don’t Know Consumers:** Producers emit events without knowledge of who will consume them, allowing for flexible, scalable systems.
- **Consumers Don’t Know About Each Other:** Each consumer processes events independently, enabling parallel and diverse processing.
- **Every Consumer Sees Every Event:** All registered consumers receive the event, managed by services like SNS or EventBridge.

### Event-Driven Use Cases
- API requests (webhooks, REST calls)
- Scheduled events (cron jobs)
- Object storage changes (file uploads)
- Database changes (new records)
- Notifications (alerts, messages)

---

## Function as a Service (FaaS)

Cloud computing offers several service models:
- **SaaS:** Software as a Service (e.g., Google Apps)
- **IaaS:** Infrastructure as a Service (e.g., AWS EC2)
- **PaaS:** Platform as a Service (e.g., AWS Beanstalk)
- **FaaS:** Function as a Service (e.g., AWS Lambda)

### FaaS Characteristics
- **No Server Management:** Code runs in response to events; no need to manage servers.
- **Cost Efficiency:** Pay only for execution time; no cost for idle resources.
- **Flexible Coding:** Supports multiple languages (JavaScript, Python, Go, C#, etc.).
- **Easy Deployment:** Upload code and run instantly; automatic versioning.
- **Automatic Scaling:** Handles thousands of parallel executions without manual intervention.
- **Event Triggers:** Functions can be triggered by file uploads, scheduled tasks, HTTP requests, etc.

---

## State in Serverless

- **Stateless Functions:** Each function invocation is independent; no memory of previous runs.
- **External State Management:** Use services like S3, Redis, or DynamoDB to persist data between invocations.

---

## Execution Duration and Cold Starts

- **Execution Limits:**
  - AWS Lambda: 5 minutes
  - Azure Functions: 10 minutes
  - Google Cloud Functions: 9 minutes
- **Long Tasks:** Must be split into smaller, coordinated functions.
- **Cold Start:** Delay when a function is invoked after inactivity, as the environment is initialized. Cold starts are usually under 100ms for most languages, but can be significant for infrequent invocations or traffic spikes.
- **Container Lifecycle:** Lambda containers are terminated after 15 minutes of inactivity, causing cold starts on next invocation.
- **Workaround:** Keep functions "warm" by periodic invocation.

---

## API Gateway

API Gateways act as intermediaries between users and backend services (like FaaS):
- **Routing:** Direct HTTP requests to the correct function/service.
- **Authentication:** Verify user identity.
- **Throttling:** Limit request rates.
- **Caching:** Store responses for repeated requests.
- **Input Validation:** Ensure data meets required formats.
- **Response Mapping:** Convert function responses to standard HTTP codes.
- **Metrics & Logging:** Track usage and performance.

**Major Providers:**
- AWS API Gateway
- Azure API Management
- Google Cloud Endpoints

---

## FaaS vs PaaS

- **Application Handling:**
  - PaaS: Always running, does not restart for each request.
  - FaaS: Starts up, handles a request, then shuts down.
- **Scaling:**
  - PaaS: Requires configuration for autoscaling.
  - FaaS: Scales automatically per request.
- **Autoscaling:**
  - PaaS: Based on CPU, memory, or network usage.
  - FaaS: Per-request scaling, more efficient.
- **Example:** AWS Elastic Beanstalk (PaaS) vs AWS Lambda (FaaS)
- **Twelve-Factor App Principles:** Both FaaS and PaaS align with modern best practices for scalable, maintainable apps.

---

## FaaS vs Containers

- **Containers:**
  - Share host OS, lightweight, fast startup.
  - Managed by Docker, Kubernetes, ECS, GKE.
  - Good for apps with multiple entry points.
- **FaaS:**
  - Fine-grained, event-driven, automatic scaling.
  - Best for event-driven applications.
- **AWS Fargate:** Serverless container service, no node management.
- **Scaling:** FaaS offers more granular, transparent scaling than containers.
- **Future:** FaaS is ideal for event-driven; containers for complex, multi-entry-point apps.

---

## #NoOps

- **NoOps:** No need to manage infrastructure (servers, scaling, etc.).
- **Serverless:** Handles infrastructure for you, but you must still monitor, secure, deploy, and debug your application.

---

## Limitations of Serverless Computing

- **Infrastructure Control:** Limited access; can choose runtime, memory, timeout, but not underlying hardware.
- **Long-Running Applications:** Not suitable for tasks exceeding execution limits.
- **Vendor Lock-In:** Tied to specific cloud provider APIs and services.
- **Cold Start:** Delayed response after inactivity.
- **Shared Infrastructure:** Multi-tenant environments can cause "noisy neighbor" and security issues.
- **Server Optimizations:** No access to optimize underlying servers; use IaaS for such needs.
- **Limited Testing Tools:** Fewer tools for deploying/coordinating multiple functions; zero-downtime deployments are challenging.
- **Security Concerns:** Each service has its own security setup, increasing the attack surface.
- **Deployment of Multiple Functions:** Tools for deploying multiple FaaS functions are still maturing (e.g., Serverless Framework, AWS SAM).

---

## Summary

Unit II covers the event-driven nature of serverless computing, the FaaS model, its benefits, comparisons with PaaS and containers, the #NoOps philosophy, and the limitations of serverless computing. Understanding these concepts is crucial for designing modern, scalable, and efficient cloud-native applications.

---

## References
- AWS Documentation
- Azure Documentation
- Google Cloud Documentation
- Serverless Framework
- Industry best practices
