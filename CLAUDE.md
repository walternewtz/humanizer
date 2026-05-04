# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## What this repo is

A Claude Code / OpenCode **skill** distributed as Markdown. There is no build, no tests, and no runtime code — the artifact is `SKILL.md`, which Claude Code loads as a slash command (`/humanizer`) by parsing its YAML frontmatter and using the body as the skill prompt.

## Source-of-truth layout

- `SKILL.md` — the skill itself. YAML frontmatter (`name`, `version`, `description`, `allowed-tools`) followed by the editor prompt with the canonical numbered pattern list and examples. Treat this as the source of truth for behavior.
- `README.md` — human-facing install/usage docs, a summarized pattern table, and the Version History.
- `WARP.md` — equivalent guidance for the Warp terminal.

When changing behavior or content, edit `SKILL.md` first and propagate any pattern/numbering/version changes to `README.md` so the two stay consistent.

## Editing rules

- **Pattern numbering is stable.** The README table and the README's full example reference patterns by number. Don't renumber unless intentionally re-doing the list everywhere.
- **Version bumps touch two places.** `version:` in `SKILL.md`'s frontmatter and the "Version History" section in `README.md`. Add a one-line entry describing what changed and why, especially for prompt fixes that address a specific failure mode.
- **Preserve YAML frontmatter formatting** in `SKILL.md` (the `---` fences, indentation under `description:` and `allowed-tools:`).

## Installing locally to test changes

```bash
mkdir -p ~/.claude/skills/humanizer
cp SKILL.md ~/.claude/skills/humanizer/
```

Then invoke `/humanizer` in a Claude Code session and paste text to verify the prompt behaves as expected.
