# my-digital-ai-twin

A personal digital twin that chats with visitors about Pankaj Pareek’s career, background, skills, and experience. It is a Gradio app backed by the OpenAI API. Career context comes from a written summary and a LinkedIn PDF. When a visitor wants to get in touch, or asks something the twin cannot answer, the app records it and sends a Pushover notification.

![Digital Twin chat](data/digital-twin.jpg)

## What it does

- Answers career questions in character as an AI digital twin.
- Loads `data/summary.txt` and extracts text from `data/linkedin.pdf` into the system prompt.
- Records an interested visitor’s name, email, and notes through the `record_user_details` tool.
- Records questions it cannot answer through the `record_unknown_question` tool.
- Sends both events to [Pushover](https://pushover.net/) so they can be followed up later.

The chat model is `gpt-5.4-mini`.

## Requirements

- Python 3.13+
- [uv](https://docs.astral.sh/uv/) (recommended) or pip
- An OpenAI API key
- A Pushover user key and application token

## Setup

```bash
git clone <your-repo-url>
cd my-ai-twin
uv sync
```

Create a `.env` file in the project root. Do not commit it.

```bash
OPENAI_API_KEY=your_openai_api_key
PUSHOVER_USER=your_pushover_user_key
PUSHOVER_TOKEN=your_pushover_application_token
```

`SENDGRID_API_KEY` is reserved for email follow-up and is not used by the chat app yet.

Place these files under `data/`:

| File | Purpose |
| --- | --- |
| `summary.txt` | Professional summary injected into the system prompt |
| `linkedin.pdf` | LinkedIn profile; text is extracted at startup |

Run the app from the project root so it can find `pyproject.toml` and `data/`:

```bash
uv run python src/my_ai_twin/app.py
```

Gradio prints a local URL (usually `http://127.0.0.1:7860`).

## Project layout

```text
my-ai-twin/
├── data/
│   ├── summary.txt       # career summary used as twin context
│   └── linkedin.pdf      # LinkedIn export used as twin context
├── src/my_ai_twin/
│   ├── app.py            # Gradio chat UI and OpenAI tool loop
│   ├── context.py        # loads profile data and builds the system prompt
│   ├── tools.py          # contact and unknown-question tools (Pushover)
│   └── styles.py         # theme, CSS, and example prompts
├── pyproject.toml
├── requirements.txt
└── .env                  # local secrets; keep out of git
```

## Notes for git

- Commit source, `pyproject.toml`, `uv.lock`, and the career files in `data/` if you want the twin to work from a fresh clone.
- Keep `.env` out of the repository. Add it to `.gitignore` before the first push.
- Rotate any key that has already been shared or committed.
