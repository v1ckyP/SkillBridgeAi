# SkillBridge AI

An AI-powered platform that analyzes resumes, conducts technical assessments, and generates recruiter-ready hiring reports.

## Features

* ATS Resume Analysis
* Skill Gap Detection
* Personalized Learning Roadmap
* Technical MCQ Assessment By AI
* AI-Based Hiring Recommendation
* Modern Responsive UI with Dark/Light Mode

### Frontend

* HTML
* CSS
* JavaScript

### Backend

* FastAPI
* Python
* Gemini API

## Project Workflow

1. Upload Resume (PDF)
2. Analyze Resume
3. Generate Technical Test
4. Submit Assessment
5. Generate Final Hiring Report

### Backend

```bash
cd backend
pip install -r requirements.txt
uvicorn main:app --reload
```

### Frontend

Open `frontend/index.html` in your browser.

## API Endpoints

* POST `/upload`
* POST `/analyze`
* POST `/generate-test`
* POST `/submit-test`
* POST `/final-report`

## Future Improvements

* Voice Interview Module
* Authentication System
* Recruiter Dashboard
* Cloud Deployment
