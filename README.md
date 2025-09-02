# Birthday Vibe Writer (Joe Rogan-Inspired)

Users want a fun, personalized birthday message that captures the high-level vibe commonly associated with Joe Rogan without impersonating him. The agent should generate a birthday message to a named recipient around a user-provided topic, while complying with safety and impersonation policies by including a clear disclaimer and avoiding direct imitation or exact quotes.

## Installation

1. Install dependencies:
```bash
pip install -r requirements.txt
```

2. Set up environment variables:
```bash
cp .env.example .env
# Edit .env with your OpenAI API key
```

## Usage

```bash
python run.py "Your input message here"
```

## Development

This agent is built using the OpenAI Agents SDK and follows canonical patterns from the official documentation.

### Files
- `agent.py` - Main agent implementation
- `run.py` - Command-line interface
- `requirements.txt` - Dependencies
- `.env.example` - Environment configuration template
