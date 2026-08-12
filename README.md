# 🤖 Intelligent Code Review AI Agent System

An enterprise-grade, multi-agent automated code review platform designed to evaluate software repositories for code quality, security vulnerabilities, performance bottlenecks, and specification compliance using AWS Bedrock LLMs and SonarQube analytics.

<p align="center">
  <img src="https://img.shields.io/badge/Python-3776AB?style=for-the-badge&logo=python&logoColor=white" alt="Python" />
  <img src="https://img.shields.io/badge/FastAPI-009688?style=for-the-badge&logo=fastapi&logoColor=white" alt="FastAPI" />
  <img src="https://img.shields.io/badge/AWS_Bedrock-FF9900?style=for-the-badge&logo=amazonaws&logoColor=white" alt="AWS Bedrock" />
  <img src="https://img.shields.io/badge/SonarQube-4E9BCD?style=for-the-badge&logo=sonarqube&logoColor=white" alt="SonarQube" />
  <img src="https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white" alt="Docker" />
</p>

---

## 📌 Overview

The **Intelligent Code Review AI Agent System** automates the peer review process by orchestrating multiple specialized AI agents. It combines static code analysis (SonarQube) with generative reasoning (AWS Bedrock LLMs) to grade submissions against technical requirements, security standards, and best practices.

### Key Capabilities
- **Multi-Agent Orchestration:** Specialized agents handle tech stack validation, security audits, maintainability grading, and scorecard evaluation concurrently.
- **Dynamic Language Detection:** Multi-tiered detection engine using file extensions, content analysis, and Pygments.
- **SonarQube Metric Parsing:** Ingests and contextualizes static code metrics (code smells, duplication, vulnerabilities).
- **Comprehensive Scoring Pipeline:** Produces a deterministic weighted total score across Quality (35%), Security (25%), Performance (20%), and Scorecard (20%).
- **Dual Interface:** High-density FastAPI Web Workspace for interactive debugging alongside a headless CLI for CI/CD pipeline automation.

---

## 🏗️ System Architecture
.                 +-----------------------------+
                  |    User Input / Web / CLI   |
                  +--------------+--------------+
                                 |
                                 v
                  +-----------------------------+
                  |         Master Agent        |
                  +--------------+--------------+
                                 |
     +---------------------------+---------------------------+
     |                           |                           |
     v                           v                           v
+------------------+       +------------------+       +------------------+
| Validation Agent |       | SonarQube Parser |       | NLPQuestion Agent|
+------------------+       +------------------+       +------------------+
|                           |                           |
+---------------------------+---------------------------+
.                           |
                            v
             +-----------------------------+
             |    AWS Bedrock Orchestrator |
             | (Claude 3.7 / Mistral Large)|
             +--------------+--------------+
                            |
                            v
              +-----------------------------+
              | JSON Report & Summary UI    |
              +-----------------------------+

### Core Components
- **Backend Framework:** FastAPI / Uvicorn REST API.
- **Orchestrator (MasterAgent):** Manages asynchronous workflow, distributes agent workloads, and aggregates findings.
- **Validation Engine (ValidationAgent):** Verifies submitted archives against expected technology stacks.
- **Requirements Auditor (NLPQuestionAgent):** Evaluates solution compliance against prompt specifications using Claude 3.7.
- **Processors:** SonarParser (JSON reports), ZipProcessor (code extraction & language detection), ChunkSplitter (token-aware code chunking).

---

## 🤖 AI Model Task Mapping

Model allocation and prompt templates are dynamically configurable via config/models.yaml.

| Task Domain | Default Model | Responsibility |
| :--- | :--- | :--- |
| **Validation** | mistral_large | Validates stack structure, extensions, and source integrity. |
| **Security Audit** | mistral_large | Detects OWASP vulnerabilities, SQLi, XSS, and insecure code patterns. |
| **Code Quality** | mistral_large | Measures cognitive complexity, code smells, and documentation coverage. |
| **Performance** | claude3_7_sonnet | Identifies execution bottlenecks and algorithmic inefficiencies. |
| **Scorecard QA** | claude3_7_sonnet | Evaluates feature completeness and innovation against criteria questions. |

---

## 📊 Scoring Methodology

The evaluation engine calculates scores across four distinct dimensions:

$$ \text{Total Score} = (0.35 \times \text{Quality}) + (0.25 \times \text{Security}) + (0.20 \times \text{Performance}) + (0.20 \times \text{Scorecard}) $$

1. **Code Quality (35% Weight):** Evaluates maintainability (0-100), code smells count, and documentation coverage percentage.
2. **Security (25% Weight):** Starts at 100 points, deducting 15 points per identified vulnerability down to a floor of 0.
3. **Performance (20% Weight):** Rates efficiency (0-100) based on algorithmic bottleneck analysis.
4. **Scorecard (20% Weight):** Computes normalized confidence scores weighted across custom prompt requirements.

---

## 💻 Output Example

json
{
  "screening_result": {
    "valid": true,
    "reason": "",
    "languages": ["Python", "JavaScript", "HTML"]
  },
  "security_findings": [],
  "quality_metrics": {
    "maintainability_score": 75,
    "code_smells": 3,
    "doc_coverage": 50
  },
  "performance_metrics": {
    "rating": 85,
    "bottlenecks": ["High cognitive complexity in master_agent.py"]
  },
  "summary": {
    "code_quality": 75,
    "security": 100,
    "performance": 85,
    "scorecard": 72.0,
    "total": 82.7
  },
  "runtime": 58.42
}
