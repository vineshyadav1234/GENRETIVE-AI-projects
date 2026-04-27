🌐 AI Text Processing Pipeline

An end-to-end Natural Language Processing (NLP) pipeline that analyzes, translates, enhances, and explains user input text using a combination of Machine Learning and Generative AI.

📌 Overview

This project processes user input through multiple stages:

Detects the tone of the sentence (Formal / Casual)
Translates English text to Hindi
Improves the translated sentence using AI
Generates a simple explanation of the original sentence
🚀 Features
Tone classification using Machine Learning
English → Hindi translation using Transformer models
AI-powered sentence enhancement
Simple explanation generation
GPU support (if available)
🛠️ Tech Stack
Python
PyTorch
Hugging Face Transformers
Scikit-learn
spaCy
Google Generative AI (Gemini API)
📂 Project Structure
.
├── main.py
├── README.md
⚙️ Installation

Install required dependencies:

pip install streamlit transformers torch scikit-learn spacy
python -m spacy download en_core_web_sm
🔑 API Configuration

Set up your Google Generative AI API key:

import google.generativeai as genai
genai.configure(api_key="YOUR_API_KEY")



▶️ Usage

Run the script:

python main.py

Then enter your input:

Enter your sentence: How are you?
🔄 Pipeline Workflow
User Input
   ↓
Tone Detection
   ↓
Translation (EN → HI)
   ↓
AI Improvement
   ↓
Explanation Generation
