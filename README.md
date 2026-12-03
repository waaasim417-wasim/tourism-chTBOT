# Kerala Tourism Chatbot

## About the Project
Kerala Tourism Chatbot is an AI-based chatbot that answers questions about Kerala tourism. It collects information from the official Kerala Tourism website and uses AI to provide relevant answers to users.

## Technologies Used
- Python
- BeautifulSoup
- Sentence Transformers
- ChromaDB
- Hugging Face Transformers
- Qwen 2.5 (AI Model)

## Features
- Answers questions about Kerala tourism.
- Retrieves information from the Kerala Tourism website.
- Uses semantic search to find relevant information.
- Provides AI-generated answers.
- Supports interactive chatting.

## How It Works
1. Collects data from the Kerala Tourism website.
2. Extracts and cleans website information.
3. Splits information into smaller chunks.
4. Converts text into embeddings.
5. Stores information in ChromaDB.
6. Searches for relevant information based on user questions.
7. Generates answers using the Qwen AI model.

## Installation

Install the required libraries:

```bash
pip install requests beautifulsoup4 sentence-transformers transformers accelerate langchain-text-splitters chromadb torch
```

## How to Run
1. Open the Jupyter Notebook.
2. Run all cells
