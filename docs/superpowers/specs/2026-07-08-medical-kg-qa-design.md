# Medical Knowledge Graph QA System Design

Date: 2026-07-08
Status: Draft for user review

## 1. Project Positioning

This project is a portfolio-ready medical knowledge graph question answering system. It should show both AI/NLP capability and full-stack engineering completeness.

The system answers common medical knowledge questions by understanding the user's question, recognizing medical entities, mapping the question to a supported intent, querying a Neo4j knowledge graph, and returning a safe natural-language answer with graph evidence.

The recommended project positioning is:

- AI/NLP highlight: medical entity recognition, intent classification, graph-grounded answer generation, and an upgrade path to BERT or LLM-based answering.
- Full-stack highlight: FastAPI backend, Neo4j graph database, Vue 3 frontend, graph visualization, Docker Compose deployment, and automated tests.
- Safety highlight: answers are constrained by graph data, include medical disclaimers, and avoid diagnosis, dosage, prescriptions, and treatment decisions.

## 2. Goals

### 2.1 User Goals

- Ask medical knowledge questions in natural Chinese.
- See concise answers grounded in the knowledge graph.
- Search diseases, drugs, symptoms, checks, departments, and foods.
- Inspect related entities through an interactive graph view.
- Understand when the system cannot answer because the knowledge base lacks evidence.

### 2.2 Engineering Goals

- Build a small but complete MVP before adding advanced models.
- Keep module boundaries clear: graph construction, question understanding, graph query, answer generation, and system services.
- Use template-based Cypher generation instead of allowing free-form database queries.
- Provide repeatable data import and local deployment.
- Add tests for entity recognition, intent recognition, query generation, API behavior, and safety fallbacks.

### 2.3 Resume Goals

- Demonstrate knowledge graph schema design and graph database usage.
- Demonstrate NLP pipeline design for medical question answering.
- Demonstrate full-stack product delivery with a usable frontend.
- Demonstrate security and safety awareness in a medical domain.
- Demonstrate measurable evaluation with test questions and intent/entity accuracy metrics.

## 3. Non-Goals and Safety Boundaries

The MVP is a medical knowledge and health education system, not a clinical diagnosis or prescription system.

The system must not:

- Give a definitive diagnosis.
- Recommend drug dosage, drug changes, or stopping medication.
- Replace a doctor or hospital visit.
- Generate emergency triage decisions.
- Hallucinate answers when graph evidence is missing.
- Directly concatenate user input into Cypher queries.

Every medical answer should include a short safety note:

> 以上信息仅供健康科普参考，不能替代医生诊断。如有不适，请及时就医。

## 4. Recommended Technical Stack

### 4.1 Backend

- Language: Python 3.11+
- Web framework: FastAPI
- Data validation: Pydantic
- ASGI server: Uvicorn
- Graph database client: official Neo4j Python Driver
- Testing: pytest, httpx

Reasoning:

- Python has strong NLP and data-processing support.
- FastAPI is suitable for typed API development and generated API documentation.
- The official Neo4j driver avoids relying on outdated wrappers.

### 4.2 Knowledge Graph

- Graph database: Neo4j Community Edition
- Local deployment: Docker Compose
- Query language: Cypher
- Import format: CSV

Reasoning:

- Neo4j is beginner-friendly and widely recognized.
- Cypher queries are easy to explain in a resume and project defense.
- Docker Compose makes the graph database reproducible for local demos.

### 4.3 NLP and QA

MVP:

- Entity recognition: medical dictionary + longest-match strategy
- Intent recognition: keyword/rule templates with confidence scores
- Answer generation: deterministic templates

Upgrade:

- Intent classification: Transformers + Chinese BERT/MacBERT
- Entity recognition: dictionary matching plus optional BERT-CRF or GlobalPointer
- LLM answering: graph-grounded response polishing only, with strict prompt constraints

Reasoning:

- The MVP stays reliable and explainable.
- The project can later show a clear evolution from rules to model-assisted NLP.
- Medical safety is easier to control when graph retrieval is the source of truth.

### 4.4 Frontend

- Framework: Vue 3
- Build tool: Vite
- Language: TypeScript
- UI library: Element Plus
- Graph visualization: AntV G6
- State management: Pinia if cross-page state becomes necessary

Reasoning:

- Vue 3 is efficient for student and portfolio projects.
- Element Plus supports quick construction of clean management-style interfaces.
- AntV G6 is well suited for interactive graph visualization.

### 4.5 Data Processing and Evaluation

- pandas for data cleaning.
- openpyxl for Excel input if needed.
- CSV as the canonical intermediate format.
- pytest fixtures for small test graphs and QA cases.
- JSON or CSV evaluation sets for entity, intent, and answer tests.

## 5. MVP Functional Requirements

### 5.1 Supported Question Types

The MVP should support these eight intents:

| Intent | Example Question | Graph Query Target |
| --- | --- | --- |
| query_symptom | 高血压有哪些症状？ | Disease -> Symptom |
| query_drug | 糖尿病可以吃什么药？ | Disease -> Drug |
| query_department | 感冒挂什么科？ | Disease -> Department |
| query_check | 肺炎需要做什么检查？ | Disease -> Check |
| query_food | 高血压不能吃什么？ | Disease -> Food |
| query_complication | 糖尿病有哪些并发症？ | Disease -> Complication |
| query_side_effect | 阿司匹林有哪些副作用？ | Drug -> SideEffect |
| query_contraindication | 阿司匹林有哪些禁忌？ | Drug -> Contraindication |

### 5.2 Core Pages

- Chat page: user asks questions and receives graph-grounded answers.
- Entity search page: search disease, drug, symptom, check, department, and food entities.
- Entity detail page: display entity attributes and direct relations.
- Graph visualization page: show local neighborhood of an entity.
- Data statistics page: show counts of entities, relations, intents, and answered questions.

### 5.3 Backend API Requirements

Recommended API surface:

- `POST /api/chat`
  - Input: question text.
  - Output: answer, entities, intent, confidence, graph evidence, safety note.
- `GET /api/entities/search`
  - Input: keyword and optional entity type.
  - Output: matched entities.
- `GET /api/entities/{entity_id}`
  - Output: entity detail and direct relations.
- `GET /api/graph/entities/{entity_id}`
  - Output: nodes and edges for graph visualization.
- `GET /api/stats`
  - Output: graph and QA statistics.
- `GET /api/intents`
  - Output: supported intents and examples.

## 6. Knowledge Graph Schema

### 6.1 Entity Types

- Disease: disease name, description, cause, prevention, common population.
- Symptom: symptom name.
- Drug: drug name, usage description, warning text.
- Department: department name.
- Check: medical check name.
- Food: food name.
- Complication: complication name.
- SideEffect: side effect name or description.
- Contraindication: contraindication name or description.

### 6.2 Relation Types

- Disease - HAS_SYMPTOM -> Symptom
- Disease - TREATED_BY -> Drug
- Disease - BELONGS_TO_DEPARTMENT -> Department
- Disease - NEED_CHECK -> Check
- Disease - RECOMMEND_FOOD -> Food
- Disease - AVOID_FOOD -> Food
- Disease - HAS_COMPLICATION -> Complication
- Drug - HAS_SIDE_EFFECT -> SideEffect
- Drug - HAS_CONTRAINDICATION -> Contraindication

### 6.3 MVP Data Scale

The first usable version should target:

- 50 diseases.
- 150 symptoms.
- 80 drugs.
- 40 checks.
- 20 departments.
- 100 foods.
- 800 to 1,200 graph relations.
- 120 to 200 labeled QA examples for evaluation.

This scale is large enough to demonstrate graph behavior while still being realistic for a student project.

## 7. System Architecture

The system has five major parts:

1. Knowledge graph construction
   - Raw data collection.
   - Data cleaning and normalization.
   - Entity and relation CSV generation.
   - Neo4j import.
   - Graph integrity validation.

2. Question understanding
   - Normalize Chinese punctuation and whitespace.
   - Match medical entities from dictionaries.
   - Classify user intent with rules in the MVP.
   - Return confidence and parse errors.

3. Graph query
   - Map intent to a predefined Cypher template.
   - Bind recognized entity names as parameters.
   - Execute Neo4j query.
   - Convert graph records into structured evidence.

4. Answer generation
   - Use templates for deterministic answers in the MVP.
   - Return "current knowledge base has no related information" when query results are empty.
   - Add safety disclaimer for medical answers.
   - In the advanced version, use LLM only to rewrite retrieved evidence into fluent language.

5. System services
   - FastAPI endpoints.
   - Frontend pages.
   - Logs for question, intent, entity, result count, and failure reason.
   - Evaluation scripts and test cases.

## 8. Data Flow

1. User enters a question in the frontend.
2. Frontend sends `POST /api/chat`.
3. Backend normalizes the question.
4. Entity recognizer extracts candidate medical entities.
5. Intent classifier predicts the question intent.
6. Query builder selects a Cypher template by intent.
7. Neo4j returns graph records.
8. Answer generator builds a natural-language answer from graph evidence.
9. API returns answer, parse result, graph evidence, and safety note.
10. Frontend renders answer and optionally shows supporting graph nodes.

## 9. Error Handling and Fallbacks

- No entity recognized: ask the user to provide a clearer disease or drug name.
- Multiple entities recognized: answer the highest-confidence entity and expose alternatives.
- Unsupported intent: show supported question examples.
- Graph query returns empty: state that the current knowledge base has no related information.
- Neo4j unavailable: return a safe service error and avoid exposing stack traces.
- LLM unavailable in advanced mode: fall back to template answer generation.

## 10. Testing and Evaluation

### 10.1 Backend Tests

- Entity recognition tests with exact names, aliases, and ambiguous names.
- Intent recognition tests for each supported intent.
- Query builder tests to ensure only approved Cypher templates are used.
- API tests for successful answers, empty results, unsupported questions, and missing question text.
- Safety tests to ensure diagnosis and dosage questions are rejected or downgraded to educational guidance.

### 10.2 Data Tests

- Detect duplicate entity names.
- Validate required CSV columns.
- Validate relation endpoints exist.
- Validate relation types are in the schema allowlist.

### 10.3 Frontend Checks

- Chat page loading, success, empty, and error states.
- Entity search empty and result states.
- Graph visualization receives stable node and edge formats.
- Responsive layout for laptop and common mobile widths.

### 10.4 Evaluation Metrics

- Intent classification accuracy.
- Entity recognition precision and recall on the labeled test set.
- Answer coverage rate.
- Empty-result rate.
- Average API response time.

## 11. Development Roadmap

### Phase 1: Design and Project Setup

- Finalize schema and API contracts.
- Create backend and frontend project skeletons.
- Add Docker Compose for Neo4j.
- Add sample CSV data.

### Phase 2: Knowledge Graph MVP

- Implement CSV validation.
- Implement Neo4j import script.
- Implement graph integrity checks.
- Prepare 50-disease sample dataset.

### Phase 3: Rule-Based QA MVP

- Implement dictionary entity recognition.
- Implement rule-based intent recognition.
- Implement Cypher template query builder.
- Implement answer templates.
- Add backend API tests.

### Phase 4: Full-Stack Demo

- Implement chat page.
- Implement entity search and detail pages.
- Implement graph visualization page.
- Implement data statistics page.

### Phase 5: AI Enhancement

- Add labeled QA dataset.
- Train or integrate BERT/MacBERT intent classifier.
- Compare rule-based and model-based intent accuracy.
- Add optional graph-grounded LLM answer polishing.

### Phase 6: Polish for Resume and Demo

- Improve README with architecture diagram and screenshots.
- Add API documentation.
- Add evaluation report.
- Add deployment instructions.
- Add resume bullet examples.

## 12. Suggested Repository Structure

```text
medical-kg-qa-system/
├── backend/
│   ├── app/
│   │   ├── api/
│   │   ├── core/
│   │   ├── kg/
│   │   ├── nlp/
│   │   ├── qa/
│   │   └── schemas/
│   ├── tests/
│   └── pyproject.toml
├── frontend/
│   ├── src/
│   │   ├── api/
│   │   ├── components/
│   │   ├── pages/
│   │   ├── stores/
│   │   └── types/
│   └── package.json
├── data/
│   ├── raw/
│   ├── processed/
│   ├── import/
│   └── evaluation/
├── knowledge_graph/
│   ├── schema/
│   ├── dictionaries/
│   └── scripts/
├── prompts/
├── rag/
├── docs/
│   ├── api.md
│   ├── schema.md
│   └── superpowers/
├── tests/
├── docker-compose.yml
└── README.md
```

## 13. Resume Bullet Draft

- Designed and implemented a medical knowledge graph QA system using FastAPI, Neo4j, Vue 3, and AntV G6, supporting graph-grounded medical question answering and interactive graph visualization.
- Built a medical NLP pipeline for entity recognition, intent classification, Cypher template generation, and safe answer generation across disease, symptom, drug, check, department, food, side effect, and contraindication domains.
- Designed a Neo4j graph schema with multi-type medical entities and relation constraints, plus repeatable CSV import, graph validation, and QA evaluation datasets.
- Added medical safety guardrails to prevent unsupported diagnosis, prescription, dosage, and hallucinated answers, returning evidence-based responses and fallback messages.

## 14. External References

- FastAPI documentation: https://fastapi.tiangolo.com/
- Neo4j Python Driver manual: https://neo4j.com/docs/python-manual/current/
- Vue documentation: https://vuejs.org/guide/introduction.html
- AntV G6 documentation: https://g6.antv.antgroup.com/

## 15. Approval Gate

This design should be reviewed before implementation. After approval, the next step is to create a concrete implementation plan with ordered tasks, file changes, verification commands, and milestones.
