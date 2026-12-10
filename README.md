# Wylth Marketing OS

A "second brain" for Claude, built for Wylth's mutual fund distributors (MFDs), following Nate Herk's four Cs: context, connections, capabilities, cadence. It was used to produce a 32-second reel, "Before the call".

**Live site (reel, routing demo, file browser, audit):** see the repository's GitHub Pages link in the sidebar.

## How to use it
Create a Claude Project, paste `CLAUDE.md` into Project Instructions, and upload the files below. `CLAUDE.md` holds the routing map that tells Claude which file answers which request.

| Path | Role | C |
|---|---|---|
| `CLAUDE.md` | Operating rules, 8 marketing roles, routing map | Connections |
| `context/business.md` | Company, operator, goal, onboarding answers | Context |
| `context/mfd.md` | The distributor customer, with page-referenced report facts | Context |
| `context/product.md` | Features, screenshot evidence, claim register | Context |
| `references/style.md` | Voice rules, Kallaway and Nate Herk notes | Context |
| `references/theme.md` | Colours, logo and format rules | Context |
| `skills/reel.md` | Step-by-step recipe for a short-form reel, with checks | Capabilities |
| `audits/log.md` | What was tested, what failed, what to fix next | Cadence |
| `prompts/` | The prompts used (P0-P12 and V1-V4) | |
| `docs/` | The website (GitHub Pages) | |

## Status
Built with Claude Code. Upload to a Claude Project and a fresh-chat retrieval test are still pending (marked in `audits/log.md`). The reel's live-action footage and narration were generated in Gemini and edited. Not published or approved by Wylth.
