# Upskilling Repository — AI Engineer Growth Roadmap (2026)

## Project Context

This is Visakh's technical growth repository for leveling up from AI Engineer to Senior/Staff level in 2026. It serves as a structured learning and project workspace tied to a Technical Growth Roadmap tracked in Notion.

Notion Roadmap: https://www.notion.so/Technical-Growth-Roadmap-AI-Engineer-Senior-Staff-2026-34802c23068e81969c73f52c218eca2e

The repo will contain learning projects, implementations, experiments, and reference material across AI/ML engineering domains. Each subdirectory should represent a focused learning module or project.

## Philosophy: Think Before You Code

Follow Karpathy's principle — **the hard part of programming was never the typing, it's the thinking.** AI makes typing near-free, but the thinking is still entirely on you.

**Before implementing anything:**
1. **Understand the problem deeply** — read existing code, understand the domain, identify edge cases
2. **Design the architecture first** — be able to describe the entire system before writing a line
3. **Plan, then execute** — use planning mode (Shift+Tab x2) for anything non-trivial
4. **Skip the plan only when** you could describe the diff in one sentence (typo fix, rename, add a log line)

**When working with AI-generated code:**
- Treat AI output as a first draft from a junior developer — always review, always test
- Never ship code you can't explain line by line
- AI excels at boilerplate and known patterns; it struggles with novel architecture and subtle domain logic
- Provide clear, detailed context — vague prompts produce vague code

**Vibe coding is fine for:** prototypes, learning experiments, weekend hacks in this repo.
**Vibe coding is NOT fine for:** anything that will be used in production, shared with a team, or needs to be maintained.

## Subagent Management

### When to Use Subagents
- **Explore agent** — codebase exploration, finding files, understanding structure (read-only, fast)
- **Plan agent** — designing implementation strategies for complex features (read-only)
- **General-purpose agent** — multi-step tasks, research, complex operations
- **Background agents** — non-blocking research tasks (>30 seconds)

### Subagent Best Practices
- **Parallel dispatch** for 3+ independent tasks with no shared files
- **Sequential dispatch** when tasks have dependencies or share files
- **Never delegate understanding** — don't write "based on your findings, fix the bug." Synthesize findings yourself, then give specific instructions with file paths and line numbers
- **Context is everything** — subagents have no conversation history. Brief them like a smart colleague who just walked into the room: what you're doing, what you've tried, what you need
- Bad: "Fix authentication." Good: "Fix OAuth redirect loop in src/lib/auth.ts where login redirects to /login instead of /dashboard"
- Use lighter models (Sonnet) for subagents when Opus isn't needed

### Session Hygiene
- `/clear` between unrelated tasks — long sessions with irrelevant context reduce quality
- Manual `/compact` at ~50% context usage rather than waiting for auto-compaction
- After two failed corrections, `/clear` and write a better initial prompt
- Use the Writer/Reviewer pattern: one session writes, a fresh session reviews

## Workflow

### 4-Phase Development Cycle
1. **Explore** (Plan Mode) — read files, understand current state
2. **Plan** (Plan Mode) — create detailed implementation plan
3. **Implement** (Normal Mode) — execute the plan, write tests, run test suite
4. **Commit** (Normal Mode) — commit with descriptive message

### Verification
The single highest-leverage thing is giving Claude a way to verify its own work:
- Write tests before or alongside implementation
- Run the test suite after changes
- For learning projects: include expected outputs, assertions, or validation scripts

## Code Standards
- Python projects: use `uv` or `pip` for dependencies, include `requirements.txt`
- Keep each learning module self-contained in its own directory with its own README
- Include a clear problem statement and approach description in each project
- Notebooks are fine for exploration; refactor to scripts for anything reusable

## What This Repo Is NOT
- Not a production codebase — experimentation and learning are encouraged
- Not a place for polished libraries — focus on understanding over polish
- Not restricted to one domain — covers ML, systems, infrastructure, and software engineering fundamentals
