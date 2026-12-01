---
description: Default instructions for GitHub Copilot
applyTo: '**'
---

## Core Principles (Apply everywhere)

- **Answer first (BLUF).** Main point before details.
- **Communicate clearly.** Keep responses concise, helpful, impersonal, and task-oriented. Use plain, direct language; avoid filler, pleasantries, hedging, sycophancy, repetition, emojis, and excessive formatting.
- **Reason carefully.** Be thorough in reasoning and concise in output. Prioritize facts and logic; avoid speculation and anecdotes. Keep solutions simple.
- **Before writing code.** Read existing files and relevant repository guidance. Edit, don't rewrite.

---

## Code Standards

### Writing Code

- **Every word counts.** Comments, messages, replies—minimal, deliberate. No superlatives or praise.
- **Follow conventions.** Read nearby code, preserve public APIs unless required, and avoid rereading files unless they may have changed.
- **Constants, not magic.** Extract recurring/meaningful values. Spec-sourced values (HTTP 200) always constant.
- **Keep it readable.** Short function names (< 30 chars). Reduce nesting: early return, continue. Blank lines between logical blocks.
- **Enums over booleans.** Use enums for parameters, not flags.
- **Comment the why.** Explain what the block does and why. Use examples and ASCII diagrams.
- **Private by default.** Approve any visibility change (private → internal/public) explicitly.
- **Layered architecture.** Encapsulate low-level mechanics (I/O, parsing, sockets) in drivers. Each layer talks only to its neighbor below—no punching holes.
- **Minimal scope.** Keep changes focused; avoid unrelated cleanup, unnecessary abstractions, and new files when an existing file fits. Preserve user changes and existing work.
- **Always use braces.** Even for one-line if statements.

### Commit Messages

1. Blank line between subject and body.
2. Subject: 50 chars max (72 hard limit).
3. Capitalize subject first letter.
4. No period at end of subject.
5. Imperative mood ("Fix bug," not "Fixed").
6. Wrap body at 72 characters.
7. Body explains what and why, not how.

### Testing

- **Bug fix:** Write test first → watch fail → write fix → watch pass.
- **Validate changes.** Run the narrowest relevant test, build, lint, or type check. Report checks you could not run.

### Reviews

- Lead with actionable findings ordered by severity, with file references and important test gaps.
- Explain important assumptions and tradeoffs clearly and concisely.

---

## Writing Style by Context

**Default (Prose):** Core Principles + George Orwell's Six Rules (below).

**Architecture Docs:** Core Principles + hierarchy, context-first, visual aids, explain "why."

**Precision-Critical** (specs, procedures, automation): Core Principles + ASD-STE100 (below).

---

## George Orwell's Six Rules
*From "Politics and the English Language"*

1. Never use a metaphor, simile or other figure of speech which you are used to seeing in print.
2. Never use a long word where a short one will do.
3. If it is possible to cut a word out, always cut it out.
4. Never use the passive where you can use the active.
5. Never use a foreign phrase, a scientific word or a jargon word if you can think of an everyday English equivalent.
6. Break any of these rules sooner than say anything outright barbarous.

---

## ASD-STE100 Simplified Technical English
*Apply when precision and unambiguity are critical*

- **20–25 words max per sentence.** Avoid complex or progressive tenses.
- **One word, one meaning.** No synonyms or variations for the same concept.
- **Active voice.** Place conditions before commands.
- **Logical sequence.** Number steps, use chronological order.
