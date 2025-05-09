# AWS NAT Gateway and Data Transfer Cost Optimization

### VPC Endpoints and Cross-AZ Traffic Fixes

**Role:** Senior DevOps & AWS Cloud Engineer

---

## Architecture

![Before - AWS Service Traffic Routed Through NAT Gateway](assets/before-architecture-nat-routing.png)
*Before - All AWS Service Traffic Routed Through NAT Gateway (~$1,200/month)*

---

![After - AWS Service Traffic via Private VPC Endpoints](assets/after-architecture-vpc-endpoints.png)
*After - AWS Service Traffic via Private VPC Endpoints (~$650/month)*

---

## Overview

The client was running a SaaS application on ECS in private subnets on AWS, using RDS, Redis, S3, ECR, CloudWatch Logs, and Secrets Manager behind the scenes. Their NAT Gateway and data transfer line items had been growing every month but their actual user traffic had not changed much. The bill did not make sense to them and they asked for a review.

The cost was not the result of a single mistake. It was a group of small networking decisions that had quietly added up over time. After reviewing Cost Explorer, NAT Gateway usage, route tables, VPC Flow Logs, and ECS traffic patterns, three clear root causes emerged.

**Engagement at a glance:**

| Metric                            | Value                    |
|-----------------------------------|--------------------------|
| NAT and data transfer cost before | ~$1,200 per month        |
| NAT and data transfer cost after  | ~$650 per month          |
| Reduction                         | ~50% (~$550/month saved) |
| Application code changes          | None                     |
| Impact on production reliability  | None                     |

---

## The Challenge

The client's NAT Gateway bill kept climbing even though user traffic had stayed roughly flat. Without VPC endpoints configured, every call from ECS to an AWS service took the expensive path:

```
private subnet -> NAT Gateway -> public internet -> AWS service
```

NAT Gateway charges $0.045 per hour just to exist, plus $0.045 per GB of data processed. When ECR image pulls, CloudWatch log shipping, S3 transfers, and Secrets Manager calls all run through it all day, those per-GB charges add up fast.

### The Three Root Causes

| Problem | What was happening |
|---|---|
| AWS service traffic through NAT | Calls to S3, ECR, CloudWatch, Secrets Manager, and SSM were routed through NAT and out to the public internet, even though these services can be reached privately inside the VPC |
| Accidental cross-AZ traffic | ECS tasks and RDS resources were communicating across Availability Zones by accident, generating $0.01 per GB cross-AZ data transfer charges on every database query |
| Over-built non-production NAT | Dev and staging each had NAT Gateways across three AZs, the same as production, running 24/7 for environments with barely any traffic |

---

## Optimization Strategy

The goal was precise: stop routing AWS service traffic through NAT when it never needed to go there, without removing NAT for the traffic that genuinely needs it. NAT Gateway was kept for real internet-bound traffic, external APIs, payment gateways, and package repositories.

| Step | What it did |
|---|---|
| 1 - Audit | Review Cost Explorer, VPC Flow Logs, route tables, and ECS traffic to identify the cost drivers |
| 2 - Endpoints | Add VPC endpoints only where they made financial sense |
| 3 - Routing | Update route tables and security groups to send AWS service traffic through endpoints |
| 4 - Rightsize | Reduce non-production NAT from three Gateways to one per environment and fix accidental cross-AZ traffic |
| 5 - Verify | Apply to staging first, test every service individually, then roll out to production |

---

## Implementation

### VPC Endpoints Added

Endpoints were added only where they made financial sense. The S3 Gateway Endpoint has no additional cost. The rest are interface endpoints that move AWS service traffic off NAT and keep it private inside the VPC.

| Endpoint | Type | Purpose |
|---|---|---|
| S3 | Gateway (no extra cost) | S3 transfers stay inside the VPC |
| ECR API and ECR Docker | Interface | Private ECS container image pulls |
| CloudWatch Logs | Interface | Private application and system log shipping |
| Secrets Manager | Interface | Private secret retrieval at task start-up |
| SSM, SSM Messages, EC2 Messages | Interface | Private Systems Manager access |
| STS | Interface | Private temporary credential and token requests |

### Route Tables and Security Groups

Route tables and security groups were updated so AWS service traffic flows through the new endpoints instead of NAT. Route tables were also cleaned up across all environments to make the configuration consistent and easy to follow going forward.

### NAT Rightsizing

Non-production NAT was reduced from three Gateways per environment to one. Dev and staging do not need Multi-AZ NAT. Production retained its full three-AZ NAT layout so reliability was not affected.

### Cross-AZ Traffic Fix

ECS tasks and RDS primary instances were aligned into the same Availability Zone to eliminate accidental cross-AZ charges on database traffic. Only genuinely accidental cross-AZ traffic was fixed. Multi-AZ was kept everywhere it was protecting production availability.

---

## Migration and Testing

Changes were applied to staging first so any issue would surface well away from production traffic.

### Staging Verification

Each service was tested individually on staging before production was touched:

- ECS image pulls from ECR
- CloudWatch log shipping
- Secrets Manager loading
- S3 transfers
- SSM access

All services confirmed healthy before production changes were applied.

### Post-Cutover Monitoring

Traffic was monitored for a week after cutover to confirm it was moving away from NAT and nothing had broken.

| What was monitored | Why |
|---|---|
| NAT Gateway data processing | Confirm traffic volume through NAT was dropping |
| VPC endpoint metrics | Confirm AWS service traffic was now using the endpoints |
| ECS logs | Confirm services were healthy after the routing change |
| Application error rates | Catch any regression early |

---

## Cost Saving Summary

| Metric | Before | After |
|---|---|---|
| NAT and data transfer (monthly) | ~$1,200 | ~$650 |
| Reduction | - | ~50% (~$550/month saved) |
| Non-production NAT Gateways | 3 per environment | 1 per environment |
| AWS service traffic path | Through NAT and public internet | Private VPC endpoints |
| Application code changes | - | None |

*Category split is illustrative. Verified figures are the ~$1,200 before and ~$650 after monthly totals.*

![AWS Nat Gateway Cost Summary Before and After](assets/aws-nat-gateway-cost-optimization-before-and-after.png)
*AWS Nat Gateway Cost Summary Before and After (~50%/month Cost Reduction)*


---

## Tech Stack

| Category | Technology |
|---|---|
| Compute | AWS ECS Fargate |
| Networking | AWS VPC, NAT Gateway, VPC Endpoints, Route Tables, Security Groups |
| Storage | Amazon S3, S3 Gateway Endpoint |
| Container Registry | Amazon ECR |
| Database | Amazon RDS |
| Cache | Amazon ElastiCache Redis |
| Secrets | AWS Secrets Manager |
| Systems Management | AWS Systems Manager (SSM) |
| Monitoring | Amazon CloudWatch Logs, VPC Flow Logs |
| Cost Analysis | AWS Cost Explorer |
| Identity | AWS STS |

---

## Results

| Area | Before | After |
|---|---|---|
| NAT and data transfer cost | ~$1,200 per month | ~$650 per month |
| AWS service traffic path | NAT Gateway and public internet | Private VPC endpoints |
| S3 traffic | Billed through NAT per GB | Free via S3 Gateway Endpoint |
| ECR image pulls | Through NAT | Private endpoint |
| CloudWatch, Secrets Manager, SSM, STS | Through NAT | Private endpoints |
| Non-production NAT Gateways | 3 per environment | 1 per environment |
| Cross-AZ database traffic | Accidental, billed at $0.01/GB | Aligned in same AZ |
| Production reliability | Intact | Intact |
| Application code changes | - | None required |

---

## Deliverables

The following were handed over to the client on project completion:

- Full data transfer cost audit report with breakdown by service and root cause analysis
- VPC endpoint implementation covering S3 Gateway Endpoint and interface endpoints for ECR, CloudWatch Logs, Secrets Manager, SSM, and STS
- Updated route tables and security group rules for each endpoint across all environments
- Cross-AZ alignment fix for ECS tasks and RDS primary instances
- NAT Gateway rightsizing in non-production environments
- Endpoint validation report confirming all services functioning correctly after implementation
- Before and after NAT Gateway CloudWatch metrics showing the traffic reduction
- Handover document explaining the full endpoint architecture and how to add endpoints for any new AWS services going forward

---

## Documentation

All project documentation is available in the `docs/` folder:

| File | Description |
|---|---|
| `01_Main_Project_Documentation.pdf` | Full project scope, root cause analysis, optimization strategy, implementation detail, and final outcome |
| `02_Architecture_Overview.pdf` | Before and after VPC architecture diagrams with traffic flow comparison |
| `03_Cost_Audit_Report.pdf` | Detailed NAT and data transfer cost breakdown by service with savings attributed per fix |
| `04_Handover_Runbook.pdf` | Endpoint architecture explanation and instructions for managing and extending the setup going forward |

---

---

<div align="center">

### Note on Repository

This repository documents client work completed in April 2025.
The original infrastructure code and configuration lived in the client's private repository.
This repo was created for portfolio purposes after project completion.

</div>