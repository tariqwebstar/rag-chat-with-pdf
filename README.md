# Chat with PDF 🤖📄

Upload any PDF and ask questions about it. The app reads the PDF, understands the content using AI, and gives you accurate answers — not just keyword matches.

---

## What You'll Build

- A Node.js backend that accepts PDF uploads
- Extracts and processes text from the PDF
- Stores the content intelligently using a vector database
- Answers questions using Google Gemini AI

---

## Tech Stack

| Technology | Purpose |
|-----------|---------|
| Node.js + Express | Backend server |
| Multer | PDF file upload handling |
| pdf-parse | Extract text from PDF |
| Google Gemini API | AI embeddings + answer generation |
| Qdrant | Vector database for semantic search |
| dotenv | Manage API keys securely |

---

## Quick Start

```bash
# 1. Go into the server folder
cd server

# 2. Install dependencies
npm install

# 3. Set up your environment variables
cp .env.example .env
# Fill in your Gemini API key and Qdrant credentials in .env

# 4. Start the server
node index.js
```

Then:
- Hit `GET /create-collection` once to set up the Qdrant collection
- Use `POST /upload` with a PDF file + a `question` field (form-data) to get answers
