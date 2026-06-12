# 🤖 AI Agents Playground

<div align="center">

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![LangChain](https://img.shields.io/badge/LangChain-Agent_Framework-green?style=for-the-badge)
![LangGraph](https://img.shields.io/badge/LangGraph-Memory_Management-orange?style=for-the-badge)
![Gemini](https://img.shields.io/badge/Google-Gemini_2.5_Flash-red?style=for-the-badge)
![OpenRouter](https://img.shields.io/badge/OpenRouter-LLM_Access-purple?style=for-the-badge)

### Building Intelligent AI Agents with LangChain, LangGraph, Gemini & OpenRouter

*A collection of practical AI applications demonstrating agent development, memory management, tool calling, and conversational AI.*

</div>

---

## 📖 Overview

This repository contains multiple AI-powered applications built using modern Generative AI frameworks. The project showcases how to create intelligent agents capable of maintaining memory, utilizing tools, and engaging in meaningful conversations.

Whether you're learning **LangChain**, exploring **LangGraph**, or building your first **Agentic AI system**, this repository provides practical examples to get started.

---

## ✨ Features

### 💬 OpenRouter Chatbot
- Interactive command-line chatbot
- OpenRouter API integration
- Support for multiple LLMs
- Easy model switching
- Simple API-based architecture

### 🛠️ LangChain Agent
- Tool-calling capabilities
- LangGraph memory integration
- Context-aware conversations
- Extensible tool architecture
- Stateful interactions

### 🩺 Medical Assistant Agent
- Conversational healthcare assistant
- Symptom discussion workflow
- Context retention using memory
- Follow-up question generation
- User-friendly interaction flow

### 🧠 Memory-Powered Conversations
- Thread-based conversation history
- LangGraph checkpointing
- Persistent agent state
- Multi-turn context management

---

## 🏗️ Architecture

```text
                    ┌─────────────┐
                    │    User     │
                    └──────┬──────┘
                           │
                           ▼
                ┌────────────────────┐
                │      AI Agent      │
                └─────────┬──────────┘
                          │
          ┌───────────────┼───────────────┐
          │               │               │
          ▼               ▼               ▼

 ┌──────────────┐ ┌─────────────┐ ┌──────────────┐
 │ LangGraph    │ │ Tool Calling│ │ Gemini/Open  │
 │ Memory       │ │ System      │ │ Router LLMs  │
 └──────────────┘ └─────────────┘ └──────────────┘
```

---

## 📂 Project Structure

```bash
AI-Agents-Playground/
│
├── openrouter_chatbot.py
├── langchain_agent.py
├── medical_agent.py
│
├── requirements.txt
├── README.md
│
└── assets/
    └── screenshots/
```

---

## 🛠️ Tech Stack

| Technology | Purpose |
|------------|----------|
| Python | Core Programming Language |
| LangChain | Agent Development |
| LangGraph | Memory & State Management |
| Google Gemini | Large Language Model |
| OpenRouter | Access to Multiple LLMs |
| Requests | API Communication |
| Google Colab | Development Environment |

---

## 🚀 Getting Started

### Clone the Repository

```bash
git clone https://github.com/yourusername/AI-Agents-Playground.git

cd AI-Agents-Playground
```

### Create Virtual Environment

```bash
python -m venv venv
```

#### Windows

```bash
venv\Scripts\activate
```

#### Linux / macOS

```bash
source venv/bin/activate
```

---

### Install Dependencies

```bash
pip install -U langchain
pip install -U langchain-google-genai
pip install -U langgraph
pip install requests
```

or

```bash
pip install -r requirements.txt
```

---

## 🔑 API Configuration

### Gemini API Key

```python
from google.colab import userdata

GEMINI_API_KEY = userdata.get("YOUR_GEMINI_API_KEY")
```

### OpenRouter API Key

```python
OPENROUTER_API_KEY = "YOUR_OPENROUTER_API_KEY"
```

---

## 💬 OpenRouter Chatbot

### Run

```bash
python openrouter_chatbot.py
```

### Example

```text
You: What is LangChain?

Bot: LangChain is a framework for developing applications powered by large language models...
```

---

## 🛠️ LangChain Agent

The agent demonstrates:

- Tool Calling
- Memory Management
- Conversation Tracking
- Gemini Integration

### Example Tool

```python
@tool
def search(query: str) -> str:
    """Search for information."""
    return f"Simulated results for: {query}"
```

### Run

```bash
python langchain_agent.py
```

---

## 🩺 Medical Assistant Agent

The Medical Assistant helps users discuss health concerns by:

- Gathering symptom information
- Asking clarifying questions
- Maintaining conversation context
- Providing educational guidance
- Encouraging professional consultation

### Run

```bash
python medical_agent.py
```

### Example

```text
Medical Agent:
Hello! I'm here to help you understand your health concerns.

User:
I have been experiencing headaches.

Medical Agent:
How long have you been experiencing these headaches?
```

---

## 🧠 Memory Management with LangGraph

This project uses LangGraph's memory checkpointing system:

```python
from langgraph.checkpoint.memory import InMemorySaver

memory = InMemorySaver()
```

### Benefits

- Persistent conversations
- Context retention
- Multi-turn interactions
- Better user experience

---

## 🎯 Learning Objectives

By exploring this repository, you'll learn:

- Agentic AI Development
- LangChain Fundamentals
- LangGraph Workflows
- Tool Calling
- Prompt Engineering
- Memory Systems
- LLM Integrations
- OpenRouter Usage
- Gemini API Development

---

## 📈 Future Improvements

- [ ] RAG Implementation
- [ ] Vector Database Integration
- [ ] Qdrant Support
- [ ] Streamlit Frontend
- [ ] Voice Assistant
- [ ] Multi-Agent Systems
- [ ] Web Search Tool
- [ ] Autonomous AI Agents
- [ ] PDF Chat System
- [ ] Knowledge Base Integration

---

## 🤝 Contributing

Contributions are welcome.

### Fork & Clone

```bash
git clone https://github.com/yourusername/AI-Agents-Playground.git
```

### Create a Branch

```bash
git checkout -b feature/amazing-feature
```

### Commit Changes

```bash
git commit -m "Add amazing feature"
```

### Push

```bash
git push origin feature/amazing-feature
```

### Open a Pull Request

---

## 📜 License

This project is licensed under the MIT License.

Feel free to use, modify, and distribute this project.

---

## 👨‍💻 Author

### Yashwanth (Yash)

AI & Generative AI Enthusiast

Currently Exploring:

- Agentic AI
- LangChain
- LangGraph
- RAG Systems
- Autonomous Agents
- LLM Engineering

---

<div align="center">

### ⭐ If you found this project helpful, consider giving it a star!

**Happy Building 🚀**

</div>
