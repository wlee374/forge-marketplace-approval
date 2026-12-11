# Forge Marketplace approval: the security questionnaire, answered from your code

Many first Forge submissions to the Atlassian Marketplace are rejected automatically, often with nothing more than "Security requirements not met". This repo lists the causes we have seen and shows how to answer the Forge security questionnaire from your own `manifest.yml` and source. It also includes an [agent skill](skills/forge-marketplace-approval/SKILL.md), so Claude Code, Codex or Cursor can run the same check on your app.

## Automatic rejections seen so far

These were observed in practice. They are not official rules.

| Cause | What happens |
|---|---|
| Forge question 3 answered "No" while the app calls `asApp()` | "Security requirements not met", about 15 seconds after the Forge tab is submitted |
| A privacy, terms, support or documentation link that doesn't open | Automatic rejection for invalid links |
| Partner verification not finished | The listing is rejected instantly |
| Privacy & Security tab or a questionnaire tab saved but not submitted | The review never starts; the ticket bot asks you to "address all required action items" |

## The Forge questionnaire, from your code

| # | Question (short) | How to tell from your code |
|---|---|---|
| 1 | User interactions? | Any UI module in `manifest.yml` means Yes |
| 1.1 | `asUser()` for user actions? | Product API calls made from resolvers use `asUser()` or `@forge/bridge` |
| 2 | Forge remote? | A `remotes:` section |
| 3 | Permission check before `asApp()`? | See below |
| 4 | Web triggers? | A `webtrigger` module |
| 5 | Display conditions? | Any `displayConditions` |
| 6 | Egress? | Anything under `permissions.external` |
| 7 | Least privilege? | Every scope in `permissions.scopes` is used by a real call |
| 8 | Sensitive data in logs? | `console.*` calls that print tokens, emails or account IDs |
| 9 | Input validation? | Resolvers and web triggers validate what they read from `payload` |
| 11–13 | Credentials and secrets? | No fields asking for Atlassian API tokens, and no keys in the source |
| 10, 14–18 | Your process | Answer honestly; the code can't tell |

**Question 3** depends on where `asApp()` runs:

- **Not used:** answer Not Applicable.
- **Only in product-event triggers, scheduled triggers or queue consumers acting on their own event:** we answered Not Applicable and passed the automatic check. We then asked Atlassian to withdraw that app before human review, so no reviewer has ruled on this case. Explain why no user is involved in the questionnaire's final "additional details" question.
- **Reachable from a resolver a user can call:** answer Yes only if the user's permission is checked first, for example with `authorize()` from `@forge/api` or by calling `/rest/api/3/mypermissions` as the user. Otherwise fix it before you submit. Atlassian's REST docs say `POST /rest/api/3/permissions/check` needs the Administer Jira permission only to check other users; `authorize()` calls it as the user. Called with `asApp()` for another user's account, it returned 403 for us.

## Privacy & Security tab

- "Store or process End-User Data outside Atlassian": Yes only if you have egress or a remote.
- "Log End-User Data": check what your `console.*` calls print.
- Legal questions such as GDPR, CCPA and CAIQ are yours to decide.

## Run the full check automatically

[Forge Marketplace Approval Pre-check](https://apify.com/bluevariation/forge-approval-precheck) reads your manifest and source and gives:
- an answer for every question, with `file:line` evidence;
- the rejection risks it found;
- a check of your listing links.

It is static only: your code is parsed and never run. It is paid per checked app.

From an AI agent, through Apify's MCP server: `https://mcp.apify.com?tools=bluevariation/forge-approval-precheck`. This needs an Apify API token.

## Agent skill

Copy `skills/forge-marketplace-approval` into `~/.claude/skills/` for Claude Code, or into your agent's skills folder.

Made by [Blue Variation](https://bluevariation.com/atlassian/), who builds Forge apps for Jira and Confluence. Corrections and new rejection cases are welcome as issues.
