# Friday Desktop Assistant

Friday is a Python-based desktop voice assistant with a PyQt5 graphical interface. It combines speech recognition, text-to-speech, desktop automation, web utilities and Google Gemini-powered responses to help users interact with their Windows desktop using natural language.

## Core capabilities

- Voice input and spoken responses.
- Desktop assistant interface built with PyQt5.
- Gemini-powered conversational assistance (requires your own API key).
- Utility actions and desktop automation.

## Configuration

Create a local `.env` file based on `.env.example` and set `GEMINI_API_KEY` to your own key. Never commit `.env` or API credentials.

## Run

Install the Python packages used by the project, then run the main backend script:

```bash
python friday_backend.py
```

> This project interacts with desktop applications. Review commands before enabling actions that open, close or modify local applications.