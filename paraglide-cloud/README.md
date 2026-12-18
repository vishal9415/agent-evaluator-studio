# Paraglide Cloud

A Vercel-hosted browser voice assistant inspired by Paraglide. Independent implementation, not a fork.

## What it does
- Voice input through browser Web Speech API where supported; text fallback.
- Optional model planning through Vercel AI Gateway.
- Browser-safe actions: open URLs, web searches, and prepared responses.
- Human approval before executing any proposed browser action.
- Designed for Vercel; no laptop service required for browser tasks.

## Boundary
A Vercel website cannot control arbitrary desktop apps, move the OS mouse, or capture the whole desktop. Those capabilities require an installed native companion and explicit OS permissions. This cloud edition is limited to approved browser actions in the active tab.

## Environment
`AI_GATEWAY_API_KEY` (optional), `AI_MODEL` (optional, default `openrouter/free`).

Deploy as a standalone Next.js app after moving this directory to its own repository. See source files in this folder.
