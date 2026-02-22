# Simple AI Resume Screener

An AI-powered resume screening tool that runs locally on your machine. This tool analyzes resumes against job descriptions using a local LLM (Large Language Model) to provide objective candidate evaluations.

## Features

- Extract text from PDF resumes
- AI-powered resume analysis against job descriptions
- Structured evaluation with match scores, strengths, and recommendations
- Completely private - runs locally on your machine
- Free to use with open-source models

## Setup

Before running the application, you need to set up your environment. We are keeping this private and free by running the AI locally on your machine.

### 1. Install Python Dependencies

```bash
pip install pymupdf ollama
```

### 2. Install Ollama

First, we need an engine to run our AI model. Ollama is the easiest way to run open-source LLMs locally.

Download and install Ollama from [ollama.com](https://ollama.com)

### 3. Download the AI Model

Once Ollama is installed, open your terminal/command prompt and run:

```bash
ollama pull llama3.2:1b
```

This downloads the Llama 3.2 1B model (a lightweight AI model that works well for resume screening).

### 4. Prepare Your Resume

Place a resume PDF file named `Sample_Resume.pdf` in the project directory, or modify the file path in `main.py` to point to your resume file.

## Running the Application

1. Make sure Ollama is running (it should start automatically after installation)

2. Run the script:

```bash
python main.py
```

3. The application will:
   - Extract text from the resume PDF
   - Send it to the local AI model for analysis
   - Display a screening report with:
     - Candidate name
     - Match score (0-100)
     - Key strengths
     - Missing critical skills
     - Recommendation (Interview/Reject)
     - Reasoning

## Customization

### Modify Job Description

Edit the `job_description` variable in `main.py` to match your specific job requirements.

### Change AI Model

You can use different Ollama models by changing the model parameter in the `screen_resume` function:

```python
response = ollama.chat(model='llama3.2:1b', messages=[...])
```

Available models can be found at [ollama.com/library](https://ollama.com/library)

## Troubleshooting

- **"Error loading resume"**: Ensure the PDF path is correct and the file exists
- **AI takes too long**: The 1B model is lightweight, but first runs may be slower. Consider upgrading to a larger model if you have more RAM
- **JSON parsing errors**: The AI might occasionally return malformed JSON. The script will display the raw output for debugging