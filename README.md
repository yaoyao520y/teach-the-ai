# Teach the AI 🎓

Teach a curious AI pupil one small thing you know. It asks questions, explains it back, tries it in a new situation — you decide whether it got it, and correct it when it does not.

- Pure browser app (single `index.html`, no build step, no backend of its own).
- Pollinations is the only backend: text generation via `https://gen.pollinations.ai/v1/chat/completions` (model `openai/gpt-5.4-mini`).
- Users connect with **Pollinations Pay** (`<polli-connect>` drop-in): requests are paid from the user's own Pollinations balance, Quest balance works, users set their own budget/expiry and can disconnect any time. No API key is embedded in this repo.
- How it works: the lesson becomes the conversation context with a "curious student" system prompt; quiz questions must be answered by applying the taught rules, and the AI must say so when the lesson doesn't cover something.

Built for the Pollinations quest “Teach the AI” (#24039).

Live app: https://yaoyao520y.github.io/teach-the-ai/

[![Made with pollinations.ai](https://raw.githubusercontent.com/pollinations/pollinations/main/packages/ui/src/brand/badge-made-with.svg)](https://pollinations.ai/?ref=badge)
