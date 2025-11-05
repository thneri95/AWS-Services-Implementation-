
# 📑 AWS Services Implementation Report

**Date:** November 5, 2025
**Company:** Abstergo Industries
**Project Lead:** Tiago Neri


## Introduction

This report details the process of **implementing AWS tools** within **Abstergo Industries**, executed by **Tiago Neri**. The main objective of the project was to select and implement **three specific AWS services** aimed at achieving **immediate cost reduction** and **operational optimization** for the company.



## Project Description

The implementation project was divided into **three phases**, each focused on a distinct cost-reduction strategy using AWS managed services.



### Phase 1: Intelligent Storage Optimization

* **Service Name:** Amazon S3 Intelligent-Tiering
* **Service Focus:** Automated storage cost optimization
* **Use Case Description:**
  To reduce costs related to data storage, we implemented **Amazon S3 Intelligent-Tiering**, which automatically moves data between access tiers based on usage patterns. This eliminated manual lifecycle configuration and ensured that infrequently accessed objects are stored at the lowest possible cost without performance impact. The estimated cost reduction in this phase is around **30% compared to standard S3 storage**.


### Phase 2: Compute Resource Efficiency

* **Service Name:** AWS Compute Optimizer + EC2 Savings Plans
* **Service Focus:** Cost-efficient compute resource allocation
* **Use Case Description:**
  During this phase, we analyzed underutilized EC2 instances using **AWS Compute Optimizer**, which provided recommendations for rightsizing and instance family changes. We then applied **EC2 Savings Plans** to secure predictable pricing for consistent workloads, achieving an estimated **35% reduction in compute expenses** while maintaining performance and availability.


### Phase 3: Serverless Architecture Adoption

* **Service Name:** AWS Lambda
* **Service Focus:** Eliminating idle compute costs
* **Use Case Description:**
  To further reduce infrastructure overhead, we migrated selected event-driven processes to **AWS Lambda**, enabling a **serverless architecture** that scales automatically with demand. This approach eliminated the need for always-on EC2 instances, cutting operational costs by approximately **40%** for the targeted workloads while increasing fault tolerance and development agility.


## Conclusion

The implementation of these AWS services at **Abstergo Industries** is projected to deliver **monthly savings of approximately $3,500**, alongside **a 25% improvement in operational efficiency** and **reduced system management overhead**. These initiatives position the company for sustainable cloud cost management and scalable growth.

We recommend continuous monitoring through **AWS Cost Explorer** and **Trusted Advisor** to ensure ongoing optimization and the potential adoption of **AWS Graviton instances** in future phases to further enhance performance per dollar.


## Appendices

* Cost analysis spreadsheet (pre- and post-implementation)
* Configuration and deployment documentation
* AWS Compute Optimizer recommendation reports

**Project Lead Signature:**

Tiago Neri



