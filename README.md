# Bug Hunter — Adversarial Bug Finding for Claude Code

[![Claude Code Skills](https://img.shields.io/badge/Claude_Code-Skills_Plugin-7c3aed)](https://docs.anthropic.com/en/docs/claude-code)
[![License: MIT](https://img.shields.io/badge/License-MIT-green.svg)](LICENSE)

A multi-agent adversarial bug hunting system for [Claude Code](https://docs.anthropic.com/en/docs/claude-code). Three AI agents — **Hunter**, **Skeptic**, and **Arbiter** — work together in an adversarial pipeline to find, challenge, and verify real bugs in your codebase with high confidence.

## Why Adversarial Bug Hunting?

Traditional single-pass code review suffers from false positives. A lone agent flags everything suspicious, but many "bugs" turn out to be non-issues once you consider framework guarantees, guard clauses, or test coverage.

Bug Hunter solves this with a **debate-based verification pipeline**:

1. The **Hunter** aggressively scans for every possible bug
2. The **Skeptic** tries to disprove each finding with counter-evidence
3. The **Arbiter** weighs both arguments and delivers a final verdict

Each agent runs in an isolated context to prevent bias contamination. The result: fewer false positives, higher confidence in real findings, and a clear severity ranking.

## Skills Included

### `/bug-hunt` — Full Adversarial Pipeline

Runs the complete 3-phase pipeline (Hunter → Skeptic → Arbiter) for maximum accuracy.

```
/bug-hunt
/bug-hunt src/api/
/bug-hunt src/utils/auth.ts,src/middleware/
```

**Output:** A verified bug report with verdicts (REAL BUG / NOT A BUG), confidence levels, and severity rankings.

### `/bug-finder` — Fast Single-Pass Scan

Runs only the Hunter agent for a quick, aggressive scan. Ideal for a first pass or when speed matters more than precision.

```
/bug-finder
/bug-finder src/
```

**Output:** A scored bug list with severity ratings (Critical +10, Medium +5, Low +1).

### `/bug-review` — Verify an Existing Bug Report

Takes an existing bug report and runs the Skeptic + Arbiter phases to adversarially verify it. Use this after `/bug-finder` or with any bug list.

```
/bug-review
```

**Output:** Each bug marked as confirmed or dismissed, with detailed reasoning.

## How It Works

```
┌─────────────────────────────────────────────────────────┐
│                    /bug-hunt pipeline                    │
│                                                         │
│  ┌─────────────┐  ┌─────────────┐  ┌─────────────────┐ │
│  │  Phase 1     │  │  Phase 2     │  │  Phase 3         │ │
│  │  BUG HUNTER  │─▶│  BUG SKEPTIC │─▶│  BUG ARBITER     │ │
│  │              │  │              │  │                   │ │
│  │  Finds all   │  │  Tries to    │  │  Weighs both     │ │
│  │  potential   │  │  disprove    │  │  arguments,      │ │
│  │  bugs        │  │  each bug    │  │  delivers final  │ │
│  │              │  │              │  │  verdicts         │ │
│  └─────────────┘  └─────────────┘  └─────────────────┘ │
│                                                         │
│  Scope ──────────▶ Bug Report ──▶ Verified Results      │
└─────────────────────────────────────────────────────────┘
```

### Agent Details

| Agent | Role | Incentive | Tools |
|-------|------|-----------|-------|
| **Hunter** | Find every possible bug | Maximizes score by reporting more bugs (+1/+5/+10 by severity) | Glob, Read, Grep |
| **Skeptic** | Challenge each finding | Gains points for disproving bugs, but risks 2x penalty for dismissing real ones | Read, Grep, Glob |
| **Arbiter** | Deliver final verdicts | Scored against ground truth — precision over speed | Full codebase access |

### What It Catches

- Logic errors and off-by-one bugs
- Null/undefined handling gaps
- Race conditions and concurrency issues
- Security vulnerabilities (injection, XSS, CSRF)
- Resource leaks and missing cleanup
- Type mismatches and API misuse
- Unhandled edge cases and boundary violations
- Error handling gaps and missing validation
- Stale state and data inconsistencies

## Installation

### From the Claude Code Marketplace

```bash
claude install-skill tjboudreaux/cc-skills-bug-hunter
```

### Manual Installation

Clone this repository into your Claude Code skills directory:

```bash
git clone https://github.com/tjboudreaux/cc-skills-bug-hunter.git
```

Then add the skill files (`.skill`) to your project or global Claude Code configuration.

## Project Structure

```
cc-skills-bug-hunter/
├── bug-hunt.skill              # Full 3-phase adversarial pipeline
├── bug-finder.skill            # Single-pass bug scanner
├── bug-review.skill            # Skeptic + Arbiter verification
├── .claude-plugin/
│   └── marketplace.json        # Plugin metadata
└── skills/
    ├── bug-hunt/
    │   ├── SKILL.md            # Pipeline orchestration logic
    │   └── references/
    │       ├── hunter-prompt.md   # Hunter agent instructions
    │       ├── skeptic-prompt.md  # Skeptic agent instructions
    │       └── arbiter-prompt.md  # Arbiter agent instructions
    ├── bug-finder/
    │   └── SKILL.md            # Single-pass scanner logic
    └── bug-review/
        └── SKILL.md            # Verification-only pipeline
```

## Example Output

### Bug Hunt Summary

```
Adversarial bug hunt complete. 4 bugs confirmed out of 11 reported.

### Confirmed Bugs
1. [Critical] BUG-03: SQL injection in user search endpoint (src/api/users.ts:47)
2. [Critical] BUG-07: Missing authentication check on admin route (src/middleware/auth.ts:23)
3. [Medium]   BUG-01: Race condition in cache invalidation (src/cache/manager.ts:89)
4. [Low]      BUG-09: Unclosed file handle in log rotation (src/utils/logger.ts:156)

### Dismissed
1. BUG-02: Framework handles this via built-in CSRF protection
2. BUG-04: Guard clause on line 34 prevents null reference
3. BUG-05: Test coverage confirms correct boundary handling
...
```

## Requirements

- [Claude Code](https://docs.anthropic.com/en/docs/claude-code) CLI
- A Claude API key with access to agent subprocesses

## Contributing

Contributions are welcome. To add or improve agent prompts:

1. Fork this repository
2. Edit the relevant prompt in `skills/bug-hunt/references/`
3. Test with `/bug-hunt` on a sample codebase
4. Submit a pull request

## License

MIT

## Author

**Travis Boudreaux** — [@tjboudreaux](https://github.com/tjboudreaux)
