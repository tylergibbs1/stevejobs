# Steve Jobsify

Run Steve Jobs' design philosophy on your product. Get a ruthless, opinionated review based on his five core principles.

## Install

Add the skill to your Claude Code project:

```bash
claude install-skill /path/to/steve-jobsify
```

Or copy `skills/steve-jobsify/` into your project's `.claude/skills/` directory.

## Usage

In Claude Code, run:

```
/steve-jobsify
```

Then point it at your product — a UI, a feature, an API, a codebase, a landing page. The skill will:

1. Understand your product's core purpose
2. Review it against Jobs' 5 principles (Simplicity, Friendliness, Minimalism, Precision, Focus)
3. Apply the Whiteboard Test — can you describe it in two sentences?
4. Produce a Kill List of everything to remove, simplify, or redesign
5. Describe the Jobsified vision of your product

## The Five Principles

| Principle | Core Question |
|-----------|--------------|
| **Simplicity** | Can someone use this without instructions? |
| **Friendliness** | Does this feel like it was made by someone who cares? |
| **Minimalism** | What can be removed without losing the core value? |
| **Precision** | Is every pixel, word, and interaction intentional? |
| **Focus** | Does everything serve the one thing this product does? |

## Rules

The skill includes 10 rules across 5 categories:

- `simplicity-no-instructions-needed` — If it needs a tutorial, it's too complex
- `simplicity-obvious-gestures` — Build on mental models people already have
- `friendly-empathy-first` — Products should feel human and caring
- `friendly-delight-in-details` — Small moments of care build trust
- `minimal-strip-to-essence` — Every element must earn its place
- `minimal-no-feature-creep` — Every feature you add dilutes every other feature
- `precision-sweat-the-invisible` — Quality in the parts nobody sees defines the whole
- `precision-pixel-perfect` — Alignment, spacing, and color must be exact
- `focus-one-thing` — One thing, done insanely well
- `focus-say-no` — Focus is about what you refuse to do

## License

MIT
