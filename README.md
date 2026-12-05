
# AI Blog Generator

An AI-powered blog writing application built with Python, Streamlit, LangChain, and Groq.

AI Blog Generator helps turn a blog topic into a structured article through a three-stage writing process: outline generation, draft creation, and final polishing.

Instead of generating the entire article in one step, the application uses separate language model chains to organize ideas, develop the content, and refine the final output.

## Features

- **Topic-based generation:** Enter a blog topic to generate a complete article.
- **Three-stage writing workflow:** Generate an outline, create a draft, and polish the final article.
- **Tone selection:** Choose between direct, normal, and friendly writing styles.
- **Human-style writing instructions:** Uses custom prompts to encourage natural, readable writing.
- **Markdown output:** Generates articles with a title and structured section headings.
- **Raw output access:** View the generated article in a separate expandable section.

## Tech Stack

| Technology | Purpose |
|---|---|
| Python | Application logic |
| Streamlit | Interactive web interface |
| LangChain | Prompt templates and model chains |
| LangChain Groq | Integration with Groq |
| Groq | Language model inference |
| GPT-OSS 20B | Language model used for generation |
| python-dotenv | Environment variable management |

## How It Works

The application follows a simple three-stage pipeline.

```text
       User enters a blog topic
                  |
                  v
       Selects a writing tone
                  |
                  v
          Outline Generation
        Opening line, headings,
            and key points
                  |
                  v
           Draft Generation
       Expand the outline into
           a complete article
                  |
                  v
           Final Polishing
        Improve readability and
         add a suitable title
                  |
                  v
           Final Blog Output
          Markdown article
```

### 1. Outline Generation

The first language model chain creates a short outline based on the selected topic and tone.

The outline includes:
- An opening line to engage the reader.
- Four section headings.
- Five key points the article should cover.

### 2. Draft Generation

The second chain expands the outline into a complete blog post.

It follows the selected writing tone and uses custom instructions to encourage natural language, concrete examples, and readable paragraphs.

### 3. Final Polishing

The final chain improves the draft while preserving its meaning.

It adds a suitable title, maintains Markdown formatting, and returns the polished article for display.

## Project Structure

```text
AI-Blog-Generator/
│
├── app.py
├── requirements.txt
├── .gitignore
└── README.md
```

| File | Description |
|---|---|
| `app.py` | Contains the Streamlit interface, prompts, and generation pipeline. |
| `requirements.txt` | Lists the Python dependencies. |
| `.gitignore` | Specifies files excluded from version control. |
| `README.md` | Project documentation. |

## Getting Started

Follow these steps to run the project locally.

### Prerequisites

- Python 3.10 or later
- pip
- A Groq API key

### 1. Clone the repository

```bash
git clone https://github.com/syed-md-moin/AI-Blog-Generator.git
```

### 2. Navigate to the project directory

```bash
cd AI-Blog-Generator
```

### 3. Create a virtual environment

```bash
python -m venv .venv
```

Activate the environment.

**Windows PowerShell**

```powershell
.venv\Scripts\Activate.ps1
```

**macOS / Linux**

```bash
source .venv/bin/activate
```

### 4. Install dependencies

```bash
pip install -r requirements.txt
```

### 5. Configure the Groq API key

Create a `.env` file in the project root directory.

Add your API key:

```env
GROQ_API_KEY=your_groq_api_key_here
```

Replace the placeholder with your actual Groq API key.

The application loads environment variables using `python-dotenv`. Keep your API key private and never commit your `.env` file to GitHub.

### 6. Run the application

```bash
streamlit run app.py
```

Streamlit will start the application and provide a local URL, usually:

```text
http://localhost:8501
```

Open the URL in your browser to access the blog generator.

## Usage

1. Open the application in your browser.
2. Enter the topic you want to write about.
3. Select a writing tone: direct, normal, or friendly.
4. Click **Generate**.
5. Wait for the outline, draft, and polishing stages to finish.
6. Read the generated blog post.
7. Expand the **Raw Blog** section to view the generated Markdown output.

## Configuration

The application uses the following Groq model:

```python
llm = ChatGroq(model="openai/gpt-oss-20b")
```

The model is configured in `app.py`.

You can change the model to another compatible model supported by your Groq account, provided the installed integration and API access support it.


## License

No license is currently specified in the repository.

If you plan to distribute or allow others to reuse this project, consider adding a license file.

## Author

**Syed Mohammed Moinuddin**

GitHub: [@syed-md-moin](https://github.com/syed-md-moin)

Project Repository: [AI-Blog-Generator](https://github.com/syed-md-moin/AI-Blog-Generator)
