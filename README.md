# 🤖 HR Resume Analyzer — AI-Powered Recruitment Automation

An end-to-end automated resume screening pipeline built with **n8n**, **Groq API**, and **LangChain**. Accepts a resume PDF and job description, uses an LLM agent to score and evaluate the candidate, saves results to Google Sheets, generates an Excel report, and emails the candidate — all automatically.

---

## 🚀 Features

- 📄 **PDF Resume Parsing** — Extracts raw text from uploaded resume PDFs
- 🧠 **AI-Powered Analysis** — Uses Llama 3.3 70B (via Groq) to evaluate resume vs. job description
- 📊 **Match Scoring** — Generates a 0–100 match score, skill match %, and experience level
- ✅ **Auto Decision** — Shortlists candidates with score ≥ 60, rejects below
- 📁 **Google Sheets Logging** — Saves every candidate's data to a central tracker
- 📎 **Excel Report** — Generates a per-candidate `.xlsx` analysis report
- 📧 **Email Notification** — Sends results directly to the candidate via Gmail

---

## 🔧 Tech Stack

| Tool | Purpose |
|------|---------|
| n8n | Workflow automation |
| Groq API | LLM inference (fast & free tier) |
| Llama 3.3 70B | Resume analysis model |
| LangChain (n8n) | AI agent + structured output parser |
| Google Sheets API | Candidate database |
| Gmail API | Email automation |
| PDF Extraction | Resume text parsing |
| Excel (XLSX) | Report generation |

---

## 🗺️ Workflow Architecture
Form Submission (PDF + Job Description)
↓
PDF Text Extraction
↓
AI Agent (Llama 3.3 70B via Groq)
├── Match Score (0-100)
├── Strengths (3-5 points)
├── Missing Skills (2-4 points)
├── Decision: Shortlisted / Rejected
├── Experience Level: Entry/Mid/Senior/Expert
└── Skill Match Percentage
↓
Structured JSON Output Parser
↓
Format Candidate Data
↓
┌───┴───┐
↓       ↓
Google   Convert
Sheets   to Excel
↓
Send Email
(with Excel attached)

---

## ⚙️ Setup Instructions

### Prerequisites
- n8n instance (self-hosted or cloud)
- Groq API key — Get one free at https://console.groq.com
- Google account (for Sheets + Gmail OAuth)



## 📊 Google Sheets Schema

| Column | Description |
|--------|-------------|
| Candidate_ID | Unique timestamp-based ID |
| Full_Name | Candidate name from form |
| Email | Candidate email |
| AI_Score | Match score (0–100) |
| Skill_Match_% | Skill overlap percentage |
| Experience_Level | Entry / Mid / Senior / Expert |
| Status | Shortlisted / Rejected |
| Missing_Skills | Comma-separated gaps |
| AI_Recommendation | 2–3 sentence summary |
| Application_Date | Date of submission |

---

## 🙋 Author

Your Name
- GitHub: https://github.com/vachan18
- LinkedIn: https://linkedin.com/in/vachan-u-s-0a5aa8128

---

## 📄 License

MIT License — feel free to use and modify.
