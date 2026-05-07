# The Modern Marketers — Claude Skills Library

Free Claude skills built for mid-to-senior marketers integrating AI into their workflows.

Each skill is a plug-in for Claude that makes it significantly better at a specific marketing task. Think of them as trained specialists you can add to Claude on demand.

→ Newsletter: [themodernmarketers.co](https://themodernmarketers.co)

---

## What's a Claude Skill?

A skill is a folder with a `SKILL.md` file inside. When you add it to Claude, it reads the instructions automatically whenever you're doing that type of work — no prompting required.

---

## Available Skills

| Skill | What it does |
|---|---|
| [`hook-writing`](./hook-writing/) | Write, improve, and score hooks for posts, emails, decks, briefs, and outreach |

More skills dropping weekly. Subscribe to [The Modern Marketers](https://themodernmarketers.co) to get notified.

---

## How to Install

### Option 1: Claude.ai (Recommended for most people)

1. Go to **claude.ai → Settings → Skills**
2. Click **Add Skill**
3. Copy-paste the contents of `SKILL.md` from the skill you want
4. Save and start a new conversation

### Option 2: Claude Code / Desktop

1. Clone this repo:
```bash
   git clone https://github.com/[your-handle]/modern-marketers-skills.git
```
2. Copy the skill folder you want into your Claude skills directory:
```bash
   cp -r modern-marketers-skills/hook-writing ~/.claude/skills/
```
3. Restart Claude

---

## How to Use a Skill

Once installed, just talk to Claude naturally. The skill triggers automatically.

**Examples:**
- "Write me 5 hook variations for a LinkedIn post about our Q2 campaign results"
- "Improve this subject line: 'Our new product is live'"
- "Score this hook and tell me what's weak"
- "I need a hook for my campaign brief opening — the brief is about reducing trial churn"

---

## Skill Philosophy

These skills are built around one principle: **marketers do more than post on LinkedIn.**

You write briefs, pitch budgets, send cold emails, present to leadership, and run campaigns — all in the same week. These skills work across all of it, not just your public content.

---

## Contributing

Have a skill idea or want to improve an existing one? Open a PR or file an issue.

If you've built a skill that would help other marketers, we'd love to include it.

---

## License

MIT — free to use, fork, and build on.

---

Built by [Vikra](https://themodernmarketers.co) · Dopecontent
