# AI product sense concepts

*Learned on paternity leave, Feb 2026*

## Core building blocks of any AI product

| Concept | What it means |
|---------|--------------|
| **Model selection** | Which LLM, and why? Tradeoffs: speed vs. intelligence vs. cost |
| **Tool calling** | LLMs can only produce text; tools let them take actions |
| **RAG** | "Search first, then answer" — retrieval augmented generation |
| **Memory** | What persists across sessions (e.g., AGENTS.md) |
| **Context engineering** | The art of filling the limited context window wisely |
| **Context rot** | Performance degrades as context fills up |

## Key insight

When an AI product fails, ask: Is it a model problem, a tools problem, a retrieval problem, or a context problem? Each has a different fix.

## Diagnostic questions

- "What tools would it need, and how good is the model at calling them?"
- "Does the agent even have the right information?"
- "What should persist (memory) vs. be retrieved on demand (RAG)?"

## Personal reminder

Cursor is just: ChatGPT + text editor + file explorer. 
"AI that can touch any file on my computer."
