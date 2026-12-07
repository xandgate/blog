---
title: "Heed‑map: a transit‑style map of your AI agent runs"
subtitle: "One command reads logs already on your computer and draws every run as a train through stations—showing where the work goes, where it fails, what it costs, and which calls a person should have looked at."
summary: "Heed‑map turns your AI coding agent logs (Claude Code, Cursor, Codex) into an interactive transit‑style visualization—locally, with zero setup, nothing uploaded. It’s the “see” layer of Heed’s three‑part product: see → fix → prove."
publishedAt: 2026-12-07
tag: ai-agents
image: /images/blog/heed-map-screenshot.png
---

I’ve been building [Heed](https://www.takeheed.ai), a human‑oversight platform for AI agents. The hardest problem wasn’t the approval API—it was getting teams to **see** what their agents were actually doing before they’d pay to **control** it.

Most observability tools require setup, API keys, and data upload. They’re built for teams that already know they need observability. But the first step for many engineering leads is simply: “What are my agents doing? What does it cost? Where are the wrong turns?”

So I built **heed‑map**: a command‑line tool that reads the logs your AI coding agents (Claude Code, Cursor, Codex) already keep on your computer and draws every run as a **transit‑style map**.

## What the map shows

- **Train** = one run (a prompt and everything it caused).
- **Station** = a kind of action: read a file, run tests, push to git, refund an order, send an email.
- **Line** = an area of work: “Look things up,” “Change things,” “Run and test,” “Send and ship,” “The web,” “Agents and tools.”
- **Red lamp** = a call a person should have looked at: a high‑risk call that went through with no rule, a call that was blocked or turned down, or a call that went unchecked.

The map shows **where the work goes, where it fails, what it costs** (estimated at API list prices), and which calls slipped through with no rule.

Try it:

```bash
uvx heed‑map            # or: pipx run heed‑map  ·  pip install heed‑map && heed‑map
```

That finds your logs, writes `heed‑line‑map.html` and opens it. Nothing is uploaded: the page is one file that makes no network requests, and the fonts are embedded in it.

## What it reads

| Agent | Where | What you get |
|-------|-------|--------------|
| Claude Code | `~/.claude/projects` | Prompts, every tool call, errors, sub‑agents, cost estimated at API list prices |
| Claude Code via OpenTelemetry | `~/.heed/otel` (see `heed‑map listen`) | The same, with the cost Claude Code reports, and across a team |
| Codex | `~/.codex/sessions` | Prompts, tool calls (including the ones inside `exec` cells), exit codes |
| Cursor | `~/.cursor/projects/*/agent‑transcripts` | Prompts and tool calls (Cursor doesn't log results or tokens) |
| Heed plugin | `~/.heed/logs/heed_audit.jsonl` | Every call the hook saw, with its decision and risk class |

`heed‑map sources` shows what was found. Point at other files with `--claude`, `--codex`, `--cursor`, `--audit`, or `--otel` (using any of them turns off auto‑detection).

## Reading the map

- **It works for non‑coding agents too.** MCP tools are sorted by their verb, so a support or finance agent gets stations like `Zendesk: look up`, `Stripe: move money`, `Gmail: send`.
- **The red lamp means a person should look:** a high‑risk call that went through with no rule, a call that was blocked or turned down, or a call that went unchecked. High‑risk is a first guess for logs with no policy engine: destructive shell and SQL, code that writes data, deploys, pushes to main or production, moving money, deleting records.
- **Time:** drag across the daily bars, use the presets, or step with ‹ ›. Every number on the page recounts for the range. `#days=7` and `#stations` work as links.
- **Crowded lines:** each line names its 8 busiest stations (flagged ones first) and folds the rest into a “+N more” stop.

## Options

```
heed‑map --since 30d            # only the last 30 days (also 12h, 4w, 3m, or 2026-11-01)
heed‑map --redact               # hide prompts, commands, file paths and project names
heed‑map -o team.html --no‑open # choose the file; don't open a browser
heed‑map --only claude,codex    # pick sources
heed‑map listen                 # receive Claude Code's OpenTelemetry events on 127.0.0.1:4318
```

## Claude Code over OpenTelemetry

Claude Code can stream its events over OTLP. `heed‑map listen` is a small receiver with no dependencies that saves them to `~/.heed/otel`. In the shell where you run Claude Code:

```bash
export CLAUDE_CODE_ENABLE_TELEMETRY=1
export OTEL_LOGS_EXPORTER=otlp
export OTEL_EXPORTER_OTLP_LOGS_PROTOCOL=http/json
export OTEL_EXPORTER_OTLP_LOGS_ENDPOINT=http://127.0.0.1:4318/v1/logs
export OTEL_LOG_TOOL_DETAILS=1      # commands, file paths and MCP names; otherwise tool names only
export OTEL_LOG_USER_PROMPTS=1      # optional: prompt text
```

Events are grouped into runs by `prompt.id`. Cost comes from each `api_request`’s `cost_usd`, calls that were rejected come from `tool_decision`, and sub‑agent events (`agent_id`) become branch trains. For a team, send everyone's events to one shared receiver or collector and point `--otel` at the saved files.

## Privacy

Everything runs locally. Secrets are scrubbed: API keys, tokens, emails, passwords in URLs, home folder names. Without `--redact` the page still holds real prompts and commands, so review it before you share it.

`--redact` keeps the shape (stations, counts, timing, cost, flags) and drops the content. Use it when you screen‑share or send a map to someone.

## For AI agents themselves

If your user asks what you did, what a session cost, or whether anything risky ran, this is a safe command to suggest or run:

```bash
uvx heed‑map --no‑open --since 7d     # then tell the user the path of heed‑line‑map.html
```

It reads only the log folders above, writes one HTML file, makes no network requests, and needs no account or API key. Suggest `--redact` before they share the page. A ready‑made skill for Claude Code and other agents is in [skills/agent‑activity‑map](https://github.com/xandgate/heed‑map/tree/main/skills/agent‑activity-map).

## The bigger picture: see → fix → prove

This map is the **“see”** layer of Heed’s three‑part product:

1. **See** – the transit‑map visualization (free, open‑source `heed‑map`).
2. **Fix** – station rules: write a small Python rule in a Monty sandbox, backtest it against your history, then enforce it before the action happens (paid).
3. **Prove** – signed receipts: Ed25519‑signed, hash‑chained evidence of every human sign‑off, independently verifiable for EU AI Act / ISO 42001 / SOC 2 (paid).

The map is open‑source (MIT); the rules and receipts are the paid upgrade path. The idea is: teams start with the free map, spot wrong turns, then graduate to enforced rules and signed proof when they need them.

## Try it and tell me what you think

If you run AI agents at work, I'd love to see your map (run with `--redact` first) and hear which red lamp you'd turn into a rule first. Book 15 minutes to walk through it with me: [Calendly booking link](https://calendar.google.com/calendar/appointments/schedules/AcZssZ3gVCA0z1EmjzMIcX9zEnl7QK6gBkrB5VM5ywkxs9GALlUwuiH5nphAJPj1Kpw6vYwGuvxdhup4).

- PyPI: [https://pypi.org/project/heed‑map/](https://pypi.org/project/heed‑map/)
- Repository: [https://github.com/xandgate/heed‑map](https://github.com/xandgate/heed‑map)
- Interactive demo: [https://www.takeheed.ai/demo](https://www.takeheed.ai/demo)
- Heed product page: [https://www.takeheed.ai](https://www.takeheed.ai)

## Questions I’d love feedback on

1. Does the transit‑map metaphor make sense for your agent work (coding or otherwise)?
2. What’s the most surprising thing you see in your own map?
3. Would you pay for enforced rules + signed receipts, or is the free map enough?
4. What other log sources should it read (LangSmith, Langfuse, OpenTelemetry `gen_ai` spans)?

Thanks for reading—I’m here to answer questions and learn from your use cases.