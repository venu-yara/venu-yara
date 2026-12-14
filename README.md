<div align="center">
  <h1>Venugopal Yara</h1>
  <h3>Principal Software Engineer | AI Platforms, Distributed Systems &amp; Cloud Architecture</h3>
  <p><strong>Louisville, KY</strong> | Remote, United States | <strong>US Citizen</strong></p>
  <img src="https://komarev.com/ghpvc/?username=venu-yara&label=Profile%20Views&color=2370f5&style=flat-square" alt="Profile Views" />
  <br/><br/>
  <a href="https://www.toptal.com/developers/resume/venu-yara#NVRzKZ"><img src="https://img.shields.io/badge/Hire_me_on-Toptal-00c3ff?style=for-the-badge&logo=toptal&logoColor=white" alt="Hire me on Toptal" /></a>
  <a href="https://linkedin.com/in/venugopal-yara-387358264/"><img src="https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white" alt="LinkedIn" /></a>
  <a href="mailto:venu.yara212@gmail.com"><img src="https://img.shields.io/badge/Email-D14836?style=for-the-badge&logo=gmail&logoColor=white" alt="Email" /></a>
</div>

---

## About me

Principal software engineer with **16+ years** building enterprise systems in **Java and Python**. For the last 4 years I have led AI and data platform engineering for **Humana's Medicare Star Ratings** program through Tata Consultancy Services: I set the architecture across 3 teams (18 engineers), lead the 5-engineer core platform team, and still ship code myself, including a **RAG assistant** used by 65 analysts, **LLM agents with guardrails**, and an **event-driven Kafka pipeline**.

Before Humana, I added AI features to FMC's order-management modernization and spent 4.5 years as a senior engineer on UPS shipment data services. I am strongest at work that needs **careful verification**: evaluation frameworks that catch regressions before release, reproducing production failures as tests, and reviewing AI-written code as rigorously as my own.

**Highlights**

- RAG assistant and two production LLM agents: analysts' lookup time down **70%**; data-quality triage time to first diagnosis from ~40 minutes to **under 10**
- Moved the ratings pipeline from nightly batch to **Kafka events** with no customer-facing downtime, reaching p95 freshness of **15 minutes or less**
- Cut model cost from **$38.40 to $20.70** per 1,000 requests through model routing, prompt trimming and caching, with no loss in evaluation scores
- Raised held-out faithfulness of AI answers from **80% to 90%** with an evaluation framework that has caught **11 regressions** before release
- Cut average incident resolution from ~3 hours to **50 minutes** with runbooks, tracing and reproducible failure tests

---

<!-- Featured projects: hidden for now. Remove this comment wrapper to show the section again.
## Featured projects

| Project | What it is | Highlights |
|---|---|---|
| **[openstars](https://github.com/venu-yara/openstars)** | Rebuilds the CMS 2027 Medicare Part C &amp; D Star Ratings from public data, plus a planner that finds the cheapest path to 4 stars and a Streamlit app | Matches CMS's published overall rating for **734 of 735** contracts, with the remaining differences documented |
| **[journalflow](https://github.com/venu-yara/journalflow)** | Durable workflow engine for LLM agents on SQLite: each step is journaled and replayed after a crash, with fenced leases, retries, durable timers and dead-lettering | A multi-process chaos test kills ~135 workers per run and every step still happens **exactly once**; that test found and fixed a real bug |
| **[hnsw-lite](https://github.com/venu-yara/hnsw-lite)** | HNSW vector search written from scratch in Python + NumPy, the algorithm behind most vector databases | **0.968 recall@10** while computing only **1.6%** of the distances that exact search needs, with benchmarks that report the tradeoffs honestly |

---
-->

## Skills

**Architecture &amp; leadership:** system and platform architecture · design review · technical roadmaps · estimation and milestones · mentoring · stakeholder communication  
**AI &amp; LLM systems:** RAG · tool-calling agents · LangGraph · Model Context Protocol (MCP) · Azure OpenAI · prompt engineering · evaluation (golden sets, LLM-as-a-judge) · guardrails · PHI redaction · model routing and caching  
**Backend &amp; distributed systems:** Java · Spring Boot · Python · FastAPI · REST / SOAP APIs · OpenAPI · Kafka · JMS / ActiveMQ · Drools · idempotency, retries and checkpointing  
**AI / ML (earlier roles):** AWS Textract · SageMaker · LightGBM · spaCy · demand forecasting · document extraction  
**Data:** PostgreSQL (pgvector, PgBouncer) · SQL Server · Oracle · PL/SQL · Redis  
**Cloud &amp; operations:** Azure (AKS, Azure OpenAI, Entra ID, Key Vault, private endpoints) · AWS (EC2, RDS, S3, SQS, Lambda, SageMaker, Textract, CloudWatch) · Docker · Jenkins · OpenTelemetry · Dynatrace · Splunk · SonarQube  
**Quality:** code review · Pytest · JUnit · Mockito · Postman · JMeter · LoadRunner · verification of AI-written code

![Python](https://img.shields.io/badge/Python-3776AB?style=flat-square&logo=python&logoColor=white)
![Java](https://img.shields.io/badge/Java-ED8B00?style=flat-square&logo=openjdk&logoColor=white)
![Spring Boot](https://img.shields.io/badge/Spring_Boot-6DB33F?style=flat-square&logo=springboot&logoColor=white)
![FastAPI](https://img.shields.io/badge/FastAPI-009688?style=flat-square&logo=fastapi&logoColor=white)
![LangGraph](https://img.shields.io/badge/LangGraph-1C3C3C?style=flat-square&logo=langchain&logoColor=white)
![Azure](https://img.shields.io/badge/Azure-0078D4?style=flat-square&logo=microsoftazure&logoColor=white)
![AWS](https://img.shields.io/badge/AWS-232F3E?style=flat-square&logo=amazonwebservices&logoColor=white)
![Kafka](https://img.shields.io/badge/Kafka-231F20?style=flat-square&logo=apachekafka&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-316192?style=flat-square&logo=postgresql&logoColor=white)
![Redis](https://img.shields.io/badge/Redis-DC382D?style=flat-square&logo=redis&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?style=flat-square&logo=docker&logoColor=white)
![Jenkins](https://img.shields.io/badge/Jenkins-D24939?style=flat-square&logo=jenkins&logoColor=white)

---

## Experience

**Principal Software Engineer, Tata Consultancy Services (Client: Humana)** · *Aug 2022 – present* · Louisville, KY  
STARS, the Medicare Star Ratings data and AI platform. I set the architecture and technical roadmap across 3 teams (18 engineers), lead the 5-engineer core platform team, and chair the program's design review panel. I designed and built the RAG assistant (FastAPI, PostgreSQL with pgvector, Azure OpenAI), a data-quality triage agent, a LangGraph analyst workflow agent, and the shared agent runtime and guardrail layer; wrapped four internal systems as MCP servers; and led the move of the ratings pipeline from nightly batch to Kafka events.

**Senior AI Engineer, FMC Corporation** · *Jun 2021 – Jun 2022* · Remote  
Order-management modernization for distributors. I built a purchase-order extraction service with AWS Textract and spaCy that drafted 62% of orders automatically, and a LightGBM demand forecasting model on SageMaker that cut forecast error from 28% to 17%. I also moved order entry and pricing into Spring Boot services on AWS and built the team's fault-tolerant Java client library.

**Senior Software Engineer, UPS** · *Dec 2016 – Jun 2021* · Louisville, KY  
Transportation Data Services. I split a legacy WebLogic shipment-data application into Spring Boot REST services, wrote interface specifications for 15 consuming applications at 99.9% uptime, and designed JMS/ActiveMQ messaging around the Drools rules engine. I also maintained a C++ rating library called through JNI, cut a nightly PL/SQL batch from 5.5 to 2.5 hours, and mentored 3 junior engineers.

**Software Engineer, SVS Technologies Limited** · *Apr 2013 – May 2015* · Remote, United States  
Application development for US insurance and retail clients: a policy-servicing portal (Spring MVC, Hibernate), REST and SOAP integrations with policy and billing systems, and an order-tracking and returns module. From 2014 I led a 3-person module team.

**Software Engineer, V-Soft Consulting Group, Inc.** · *Aug 2010 – Mar 2013* · Remote, United States  
Java/J2EE modules for a US healthcare client's provider credentialing portal, SOAP claim-status services used by 3 partner systems, and SQL Server features for a staffing client.

---

## Education &amp; certifications

- **M.S. Computer Science**, Northwestern Polytechnic University (now San Francisco Bay University), Fremont, CA (2016)
- **AWS Certified Solutions Architect – Associate**, Amazon Web Services
- **Microsoft Certified: Azure Administrator Associate (AZ-104)**, Microsoft

---

<div align="center">
  <em>Open to principal and staff engineering roles in AI platforms, distributed systems and cloud architecture: full-time or contract.</em>
</div>
