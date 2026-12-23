# CIBIL AI Assistant - Java + Spring AI

An AI-powered banking assistant that explains CIBIL Score, checks loan eligibility, 
calculates max loan amount, and generates a full CIBIL report - using Java Tools for 
100% accurate calculations, not LLM guessing.

Built with **Spring Boot + Spring AI + Ollama (llama3.2) + RAG + Tool Calling**

> LLM does language. Java Tools do calculations. RAG provides facts.

---

## 🚀 Live Demo

**Video Demo:** [Add your Loom / YouTube link here]
**Screenshots:** See `/screenshots` folder

![CIBIL Chat UI](screenshots/chat-ui.png)
![Full Report](screenshots/full-report.png)

---

## ✨ Features

### 1. Chat with CIBIL AI
Ask in plain English:
- "My CIBIL score is 720 and salary is 60000, am I eligible?"
- "What is my max loan?"
- "Give me full report"

### 2. RAG - No Hallucination
- CIBIL knowledge loaded from `cibil-knowledge.txt` into VectorStore
- AI answers only from your documents + tools
- No made-up CIBIL rules

### 3. Tool Calling - Accurate Calculations
AI does NOT calculate. It calls Java Tools:

| Tool | What it does | Logic |
| :--- | :--- | :--- |
| `calculateEligibility` | Checks eligibility | Score >= 650 = Eligible, < 650 = Not Eligible |
| `calculateMaxLoan` | Calculates max loan | Salary x 20 (if eligible) |
| `generateFullReport` | Full report | Score + Salary + Eligibility + Max Loan + Tips |

Example:
- Input: Score 720, Salary ₹60,000
- Output: Eligible ✅ | Max Loan ₹12,00,000

- Input: Score 580, Salary ₹50,000
- Output: Not Eligible ❌ | Improve score by 70 points

### 4. Chat Memory
Remembers conversation - you can ask "and what about max loan?" without repeating score.

### 5. Guardrails
Blocks off-topic questions. Only answers CIBIL / Loan / Credit related queries.

---

## 🛠️ Tech Stack

- **Language:** Java 17+
- **Backend:** Spring Boot 3.x, Spring Web, Spring AI
- **AI:** Ollama - llama3.2, Spring AI ChatClient, Advisor (ChatMemory, VectorStore)
- **RAG:** InMemoryVectorStore + Text Reader + TokenTextSplitter
- **Frontend:** HTML, CSS, JavaScript, Chat UI
- **Tools:** Maven, Postman, Git, Docker (optional)
- **DB:** In-memory for demo (can be extended to MySQL / Postgres)

---

## 📁 Project Structure

cibil-ai-assistant/
├── src/main/java/com/cibil/ai/
│   ├── controller/
│   │   └── CibilChatController.java   # REST API - /api/chat
│   ├── service/
│   │   └── CibilAiService.java       # ChatClient + Advisors + Tools
│   ├── tools/
│   │   └── CibilTools.java           # @Tool - eligibility, maxLoan, fullReport
│   ├── config/
│   │   └── RagConfig.java            # VectorStore + Document Reader
│   └── CibilAiApplication.java
├── src/main/resources/
│   ├── static/
│   │   └── index.html                # Chat Frontend
│   ├── cibil-knowledge.txt           # RAG Knowledge Base
│   └── application.properties
├── screenshots/
└── README.md


---
JAVA SCRIPT
## ⚙️ How To Run

### 1. Prerequisites
- Java 17+
- Maven
- Ollama installed

### 2. Pull Model
```bash
ollama pull llama3.2
ollama serve


3. Run App
git clone https://github.com/[your-username]/cibil-ai-assistant.git
cd cibil-ai-assistant
mvn spring-boot:run

4.Open Browser
http://localhost:8080

🧪 How To TestTest Case 1 - Eligible UserInput: My CIBIL is 800, salary 80000, am I eligible?
Expected: Eligible ✅ | Max Loan ₹16,00,000Test Case 2 - Not Eligible UserInput: My CIBIL is 600, salary 50000
Expected: Not Eligible ❌ | Need +50 points to reach 650Test Case 3 - Tool Calling TestInput: Give me full report for 750 score and 70000 salary
Expected: Calls generateFullReport tool and shows full breakdown

Postman Testing
POST http://localhost:8080/api/chat
Body: { "message": "My CIBIL is 720, salary 60000" }
