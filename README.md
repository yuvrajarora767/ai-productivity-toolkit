# 🚀 AI Productivity & Recruitment Toolkit

An interactive AI-powered application designed to automate and streamline technical workflows, particularly in recruitment, sourcing, and development operations. Built using Python, the Google Gemini API, and Gradio.

## 🎯 Project Overview
This project demonstrates the practical application of advanced **Prompt Engineering** techniques to transform open-source or proprietary Large Language Models (LLMs) into specialized workflow assistants. 

The application utilizes strict constraints, role-playing, and context framing to handle unstructured data, proving that complex hiring and productivity bottlenecks can be solved with well-architected AI solutions.

## ✨ Core Features & Prompt Techniques

* **Resume Parser (JSON Extraction):** Utilizes explicit constraint prompting to force the AI to extract candidate data (name, experience, skills) from unstructured text and output it strictly as a structured, programmatic JSON object.
* **Cold Email Generator (Few-Shot Prompting):** Leverages few-shot examples to calibrate the model's tone, generating highly tailored, professional outreach emails bridging candidate profiles with target roles.
* **Code Debugger (Zero-Shot Prompting):** Employs role-assignment (acting as a Senior Developer) to instantly review, debug, and rewrite broken code snippets, such as identifying SQL injection vulnerabilities in Java/JDBC implementations.
* **Executive Summarizer:** Compresses lengthy technical texts or profiles into easily readable executive summaries.

## 🛠️ Tech Stack
* **Language:** Python 3
* **AI Model:** Google Gemini 3.6 Flash (via `google-generativeai` SDK)
* **Interface:** Gradio (for rapid UI deployment)
* **Environment:** Google Colab

## 🚀 How to Run Locally
1. Clone this repository to your local machine.
2. Install the required dependencies:
   `pip install gradio google-generativeai`
3. Obtain a Gemini API key from Google AI Studio.
4. Set your API key in the script or environment variables.
5. Run the Python script to launch the local Gradio web server. 

## 💡 Use Case
This toolkit is engineered to showcase how targeted prompt transformations can replace manual administrative tasks, serving as a proof-of-concept for integrating AI into Applicant Tracking Systems (ATS) or developer environments.
