# Career Roadmap: AI Engineer

**Timeline:** December 2026 – June 2027 (portfolio preparation in December; structured learning from January)  
**Primary target:** Entry-level AI Engineer / Applied AI Developer  
**Supporting skill set:** Python backend development, full-stack application development, machine learning, and practical AI integration.

This roadmap is designed for an MSc Computer Science student building a credible, demonstrable portfolio. The goal is not to learn every tool. The goal is to become capable of building, evaluating, deploying, and explaining useful software systems that incorporate AI.

---

## 1. Career direction

### Target role

Aim for **AI Engineer / Applied AI Developer** roles, while remaining eligible for Python Developer and Backend Developer opportunities.

Build depth in:

- **Python engineering:** clean code, OOP, data structures, testing, debugging, and project structure.
- **Backend development:** FastAPI, REST APIs, authentication basics, PostgreSQL, and deployment.
- **Machine learning:** data preparation, model training, evaluation, error analysis, and reproducibility.
- **Applied AI:** model/API integration, embeddings, retrieval-augmented generation (RAG), and evaluation.
- **Frontend fundamentals:** React, TypeScript, Tailwind CSS, and shadcn/ui to build usable interfaces.
- **Engineering practice:** Git/GitHub, Docker, documentation, and clear technical communication.

### Suggested technology stack

| Area | Primary tools |
|---|---|
| Programming | Python, SQL, JavaScript/TypeScript |
| Backend | FastAPI, Pydantic, REST APIs |
| Database | PostgreSQL, SQLAlchemy |
| Data and ML | NumPy, pandas, Matplotlib, scikit-learn, PyTorch |
| Applied AI | Hugging Face, embeddings, RAG, LangChain (learn after fundamentals) |
| Frontend | React, TypeScript, Tailwind CSS, shadcn/ui |
| Deployment | Git, GitHub, Docker, Streamlit or a free hosting option |
| Quality | pytest, logging, type hints, README documentation |

Do not try to master every item simultaneously. Prioritize Python, SQL, FastAPI, ML fundamentals, Git, and deployment first.

---

## 2. December 2026: Portfolio preparation

Use December to present your existing work professionally before starting the January learning roadmap. This is a preparation month, not a separate intensive technology-learning phase.

**Focus**
- Create or improve a personal portfolio website that introduces you, your skills, and your projects.
- Polish the GitHub profiles and READMEs for JALNETRA and HemoScan AI.
- Add clear project descriptions, features, technology stacks, setup instructions, screenshots, and limitations.
- Pin your strongest repositories on GitHub and remove or archive unfinished experiments that weaken the presentation.
- Prepare a first version of your resume and LinkedIn profile around Python, backend development, data/ML, and applied AI.
- Check that project links, screenshots, installation steps, and demo links actually work.

**Deliverables**
- A working personal portfolio website (keep the first version simple and responsive).
- Two polished flagship project READMEs: JALNETRA and HemoScan AI.
- An updated GitHub profile with relevant pinned repositories.
- A first-draft resume and updated LinkedIn profile.
- A short project explanation for each flagship project that you can use in interviews.

**Suggested order**
1. Start with the portfolio structure and About section.
2. Add JALNETRA and HemoScan AI project pages/cards with accurate details.
3. Add skills, GitHub, LinkedIn, and contact links.
4. Test the website on desktop and mobile, then publish it using a free hosting option if available.
5. Review the resume and project descriptions for accuracy. Do not claim skills, results, or features you cannot demonstrate.

## 3. Six-month implementation plan

### Month 1 — January 2027: Python and software engineering foundations

**Focus**
- Strengthen Python fundamentals: functions, collections, OOP, exceptions, modules, files, and virtual environments.
- Practice problem-solving and core data structures.
- Learn Git workflows: branches, commits, pull/push, merge conflicts, and meaningful commit messages.
- Learn SQL fundamentals: joins, grouping, subqueries, constraints, and indexes.
- Write maintainable Python with type hints, logging, and basic tests.

**Deliverables**
- A well-structured Python project with a README and tests.
- A GitHub repository showing regular, meaningful commits.
- A small SQL-backed application or data-analysis project.
- A record of solved DSA problems with explanations.

### Month 2 — February 2027: Backend development

**Focus**
- Learn HTTP, JSON, REST conventions, status codes, and API design.
- Build APIs with FastAPI and Pydantic.
- Connect FastAPI to PostgreSQL using SQLAlchemy.
- Learn validation, error handling, environment variables, and basic authentication concepts.
- Test endpoints with pytest and an API client.

**Deliverables**
- A complete CRUD REST API with PostgreSQL.
- API documentation and setup instructions.
- Automated tests for core endpoints.
- A deployed demo if a reliable free hosting option is available.

### Month 3 — March 2027: Machine learning foundations

**Focus**
- Learn supervised and unsupervised learning concepts.
- Study train/validation/test splits, leakage, cross-validation, and class imbalance.
- Practice feature engineering and preprocessing with pandas and scikit-learn.
- Evaluate models with suitable metrics; understand precision, recall, F1, ROC-AUC, and confusion matrices.
- Learn experiment tracking, reproducible seeds, and error analysis.
- Review the fundamentals of neural networks and PyTorch.

**Deliverables**
- One end-to-end ML project with a documented problem statement.
- A reproducible training and evaluation pipeline.
- Baseline comparisons and honest limitations.
- A clear explanation of why the selected metrics fit the task.

### Month 4 — April 2027: Applied AI and LLM applications

**Focus**
- Understand tokens, context windows, prompting, and model limitations.
- Learn embeddings, vector similarity, chunking, and retrieval.
- Build a small retrieval-augmented generation (RAG) application over a controlled document collection.
- Add source references and evaluate retrieval and answer quality.
- Learn Hugging Face model and dataset workflows.
- Treat frameworks such as LangChain as optional accelerators, not substitutes for understanding the underlying components.

**Deliverables**
- An AI Research Assistant prototype that answers questions from supplied documents.
- Retrieval evaluation examples and a small test set.
- Clear source attribution in generated answers.
- A documented discussion of hallucination risks, privacy, and limitations.

### Month 5 — May 2027: Full-stack integration and deployment

**Focus**
- Learn React components, state, props, hooks, and API calls.
- Learn TypeScript fundamentals.
- Build interfaces with Tailwind CSS and shadcn/ui.
- Connect a frontend to a FastAPI backend.
- Containerize an application with Docker.
- Add input validation, loading/error states, logs, and deployment documentation.

**Deliverables**
- One full-stack AI application with a working backend and frontend.
- A Dockerfile and environment-variable example.
- A deployment or reproducible local setup.
- Screenshots, architecture diagram, and a strong project README.

### Month 6 — June 2027: Portfolio, interview preparation, and applications

**Focus**
- Improve the strongest projects instead of starting many unfinished ones.
- Review Python, SQL, DSA, APIs, databases, ML concepts, and model evaluation.
- Practice explaining architecture, trade-offs, bugs, experiments, and limitations.
- Improve GitHub repository quality and LinkedIn/resume descriptions.
- Apply consistently to internships, fresher roles, and suitable entry-level positions.
- Practice technical and project-based interviews.

**Deliverables**
- Three polished flagship repositories.
- A concise, project-focused resume and updated LinkedIn profile.
- A portfolio page or pinned GitHub repositories.
- Interview notes and a record of applications.
- A clear explanation/demo for each flagship project.

---

## 4. Portfolio projects

Prioritize quality, evidence, and clear documentation. These projects build on existing work rather than requiring a collection of unrelated demos.

### Project 1 — AI Research Assistant

**Purpose:** Search a collection of academic papers or notes and answer questions with traceable source references.

**Core features**
- Document upload and text extraction.
- Chunking and embedding generation.
- Semantic retrieval.
- Answers grounded in retrieved passages.
- Source/page references where available.
- Evaluation examples for retrieval relevance and answer faithfulness.

**Engineering evidence**
- A clean backend/API structure.
- A documented ingestion and retrieval pipeline.
- A small evaluation dataset.
- Explicit limitations and privacy notes.

### Project 2 — JALNETRA: Maharashtra Groundwater Intelligence

**Purpose:** Explore groundwater assessment indicators across Maharashtra districts and talukas.

**Improve the existing project**
- Explain groundwater assessment categories and extraction-stage indicators clearly.
- Make district and taluka comparisons easy to interpret.
- Show data source, year coverage, units, and missing-data limitations.
- Keep charts tied to the underlying dataset and avoid unsupported conclusions.
- Add tests for data loading, filtering, and important calculations.
- Improve the README with screenshots, architecture, and reproducible setup steps.

**Repository:** https://github.com/vinay2404-prog/Groundwater-stress-maharashtra

### Project 3 — HemoScan AI: Blood Smear Analysis Research Prototype

**Purpose:** Demonstrate object detection and a measurable preprocessing experiment on blood-smear images.

**Improve the existing project**
- Explain the baseline detector and quality-aware preprocessing method.
- Preserve paired, reproducible evaluation.
- Report per-class and aggregate metrics with uncertainty where appropriate.
- Document dataset provenance, split strategy, and limitations.
- Keep the interface and reports explicit that this is a research prototype, not a diagnostic tool.

**Repository:** https://github.com/vinay2404-prog/Blood-cell-detection

### Project 4 — AI Coding Assistant (stretch project)

**Purpose:** Build a constrained assistant that can inspect a project and help with code-related tasks.

**Possible scope**
- Read selected project files.
- Answer questions with file/line references.
- Explain functions and dependencies.
- Suggest changes as patches for human review.
- Include tests and safeguards; do not execute arbitrary generated commands by default.

Build this only after the first three projects are stable. It is a stretch project, not a prerequisite for applying to jobs.

---

## 5. Weekly study routine

Use a sustainable routine alongside MSc classes and assignments. Adjust the hours during exams; consistency matters more than an unrealistic daily target.

| Activity | Suggested weekly time |
|---|---:|
| Python / DSA practice | 5–6 hours |
| Main roadmap topic | 6–8 hours |
| Portfolio project implementation | 5–7 hours |
| SQL and backend practice | 2 hours |
| English communication | 2 hours |
| Revision and weekly review | 1 hour |
| **Total** | **21–26 hours** |

### Example daily structure

- **Session 1:** 60–90 minutes of focused learning.
- **Session 2:** 60–90 minutes implementing what was learned.
- **Short practice:** 30–45 minutes of Python/DSA or SQL.
- **Communication:** 15–20 minutes of English speaking or technical explanation.

Keep a weekly log containing what you learned, what you built, what failed, and what you will do next.

---

## 6. Free learning resources

Prefer official documentation and free courses. Some platforms offer optional paid certificates or features; the learning material linked here can be accessed without purchasing a course.

| Topic | Resource |
|---|---|
| Python | [Official Python Tutorial](https://docs.python.org/3/tutorial/) |
| DSA practice | [LeetCode](https://leetcode.com/) and [HackerRank](https://www.hackerrank.com/) |
| SQL | [SQLBolt](https://sqlbolt.com/) |
| Git | [Pro Git book](https://git-scm.com/book/en/v2) |
| FastAPI | [FastAPI documentation](https://fastapi.tiangolo.com/tutorial/) |
| PostgreSQL | [PostgreSQL tutorial](https://www.postgresql.org/docs/current/tutorial.html) |
| pandas | [pandas getting started](https://pandas.pydata.org/docs/getting_started/index.html) |
| scikit-learn | [scikit-learn tutorials](https://scikit-learn.org/stable/tutorial/index.html) |
| PyTorch | [PyTorch tutorials](https://pytorch.org/tutorials/) |
| Hugging Face | [Hugging Face course](https://huggingface.co/learn) |
| React | [React Learn](https://react.dev/learn) |
| TypeScript | [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html) |
| Tailwind CSS | [Tailwind documentation](https://tailwindcss.com/docs) |
| shadcn/ui | [shadcn/ui documentation](https://ui.shadcn.com/docs) |
| Docker | [Docker Get Started](https://docs.docker.com/get-started/) |

---

## 7. Job-readiness targets

By the end of this roadmap, aim to be able to:

- Write readable Python and explain core language features.
- Solve common beginner/intermediate DSA problems and explain the approach and complexity.
- Write SQL queries involving joins, aggregation, and subqueries.
- Design and implement a REST API with FastAPI and PostgreSQL.
- Explain an ML workflow from data splitting through evaluation and error analysis.
- Build a basic RAG application and explain retrieval, embeddings, and failure modes.
- Connect a frontend to a backend API.
- Use Git confidently and provide reproducible project setup instructions.
- Explain the architecture, trade-offs, results, and limitations of each portfolio project.
- Communicate technical decisions clearly in English.

### Application strategy

Apply to relevant roles rather than waiting until every roadmap item is complete:

- Python Developer Intern / Trainee
- Backend Developer Intern / Trainee
- Machine Learning Intern
- AI Engineer Intern / Applied AI Intern
- Junior Python or AI application developer roles

Tailor the resume to each role. For backend applications, emphasize Python, FastAPI, SQL, testing, and deployment. For AI/ML applications, emphasize evaluation methodology, reproducibility, model limitations, and measurable project work.

---

## 8. Progress tracker

Update this checklist as you complete work. Completion means you can demonstrate the skill or deliverable, not merely that you watched a tutorial.

### December portfolio preparation
- [ ] Personal portfolio website created and published
- [ ] JALNETRA README and screenshots polished
- [ ] HemoScan AI README and screenshots polished
- [ ] GitHub profile and pinned repositories updated
- [ ] First-draft resume and LinkedIn profile updated

### Foundations
- [ ] Python fundamentals and OOP
- [ ] DSA practice with explanations
- [ ] SQL joins, aggregation, and subqueries
- [ ] Git and GitHub workflow
- [ ] Testing, type hints, and debugging

### Backend
- [ ] FastAPI REST API
- [ ] PostgreSQL integration
- [ ] Validation and error handling
- [ ] Automated API tests

### Machine learning and AI
- [ ] Reproducible ML pipeline
- [ ] Correct train/validation/test methodology
- [ ] Metrics and error analysis
- [ ] RAG prototype with source references
- [ ] Small evaluation set and documented limitations

### Portfolio and career
- [ ] JALNETRA README and project quality improved
- [ ] HemoScan AI experiment and limitations documented
- [ ] AI Research Assistant completed
- [ ] Full-stack application deployed or reproducible locally
- [ ] Resume and LinkedIn updated
- [ ] Project demos and interview explanations prepared
- [ ] Applications and interview practice started

---

## 9. Working principles

1. **Build while learning.** Every major topic should produce a working artifact.
2. **Do not exaggerate results.** Report only experiments and metrics that were actually measured.
3. **Prefer depth over project count.** Three well-explained projects are stronger than many incomplete clones.
4. **Document reproducibility.** Include setup steps, dependencies, data sources, and known limitations.
5. **Use AI tools as assistants.** Understand, test, and verify code rather than submitting code you cannot explain.
6. **Review every week.** Adjust the plan based on progress, MSc workload, and job requirements.
7. **Start applying before the roadmap is fully complete.** A roadmap is a guide, not a gate.

**End goal:** Become a strong entry-level Python/backend developer with practical AI engineering capability and a portfolio that demonstrates real implementation, evaluation, and communication skills.
