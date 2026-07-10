# Production-Grade Data Engineering

![Python](https://img.shields.io/badge/Python-3.11+-blue.svg)
![SQL](https://img.shields.io/badge/SQL-Advanced-orange.svg)
![Docker](https://img.shields.io/badge/Docker-Containerized-blue.svg)
![Terraform](https://img.shields.io/badge/Terraform-IaC-purple.svg)

## 📌 Mission Statement
This repository is not a collection of isolated tutorials. It is an evolutionary architecture project designed to master Data Engineering from the bare metal to distributed cloud systems. The goal is to build scalable, idempotent, and production-ready data pipelines, treating data code with the same rigor as backend software engineering.

## 🏗️ The Evolutionary Architecture
The project is built in three progressive stages, solving specific bottlenecks at each phase.

### Phase 1: The Local Bottleneck (OS, Python, PostgreSQL)
**Objective:** Process large volumes of data on severely constrained hardware.
*   **Concepts applied:** Linux I/O stream redirection, Python memory profiling (generators/chunks), Pytest (TDD), Dimensional Modeling (Star Schema).
*   **Challenge:** Ingest a 10GB dataset into PostgreSQL using a strict 1GB RAM limit without Out-Of-Memory (OOM) errors.

### Phase 2: The Idempotent Lakehouse (Storage Formats, Airflow, dbt)
**Objective:** Transition from row-based RDBMS to columnar storage and introduce orchestration.
*   **Concepts applied:** Apache Parquet, Open Table Formats (Iceberg/Delta), Apache Airflow DAGs, dbt (Data Build Tool).
*   **Challenge:** Guarantee 100% idempotency. Rerunning a pipeline 50 times for the same logical date must result in the exact same state without duplicate records.

### Phase 3: The Cloud Scale (Terraform, AWS/GCP, Apache Spark)
**Objective:** Deploy infrastructure as code and handle distributed computing bottlenecks.
*   **Concepts applied:** Terraform (IaC), Docker multi-stage builds, Apache Spark internals (Catalyst Optimizer), Data Skew resolution.
*   **Challenge:** Provision a cloud environment via CLI, execute a distributed PySpark job, solve a forced data skew bottleneck, and tear down the infrastructure automatically.

## ⚙️ Core Engineering Principles Enforced
1.  **Code is a Liability:** Less code is better. Leverage SQL and database engines before writing complex Python transformations.
2.  **No Silent Failures:** Pipelines must fail loudly and explicitly. Proper exception handling and logging are mandatory.
3.  **Idempotency by Default:** Every DAG and transformation is designed to be rerun safely at any time.
4.  **Security:** No hardcoded credentials. Strict IAM policies and `.env` management.

## 🚀 Getting Started
*(Instructions for cloning, setting up the virtual environment, and spinning up the initial Docker containers will be added as Phase 1 is developed.)*