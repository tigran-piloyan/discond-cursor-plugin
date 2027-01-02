# Discond for Grok Build (formerly Cursor)

[![MCP Badge](https://lobehub.com/badge/mcp/tigran-piloyan-discond-cursor-plugin)](https://lobehub.com/mcp/tigran-piloyan-discond-cursor-plugin)

Search live discounts at UAE restaurants, cafés, spas and shops from Grok Build's agent.
Discond brings together Fazaa, The Entertainer, Talabat, Careem, Privilee, Smiles,
bank and card offers and more.

This plugin adds the Discond MCP server (`https://mcp.discond.ae/mcp`, read-only).

- Searching works without an account.
- Full offer details and redeem links need a free Discond account. Grok Build opens
  Discond sign-in (Google) the first time you ask for one. Disconnect any time in
  Account → Connected apps on www.discond.ae.

Example prompts:

1. Find sushi places with discounts near Dubai Marina, nearest first.
2. Which discount programmes work at YO! Sushi, and which gives the most off?
3. Show me the redeem link for the best deal at Hako Sushi.

## Agent skills

Four ready-made skills that use the Discond MCP server. Install them in Claude Code,
Grok Build, Codex and other agents with [skills.sh](https://skills.sh):

```bash
npx skills add tigran-piloyan/discond-mcp
```

- `uae-discounts`: find live deals at a merchant, in an area or in a category.
- `uae-restaurant-picker`: pick a place to eat by area, cuisine, budget and must-haves.
- `uae-places-finder`: suggest gyms, spas, hotels, kids activities and other places near an area.
- `uae-best-card-at-place`: compare which card or membership gives the most off at one place.

Manual setup without the plugin:

```json
{ "mcpServers": { "discond": { "url": "https://mcp.discond.ae/mcp" } } }
```

Docs: https://www.discond.ae/en-us/developers?utm_source=github&utm_medium=referral&utm_campaign=plugin-readme ·
Privacy: https://www.discond.ae/en-us/privacy ·
Terms: https://www.discond.ae/en-us/terms ·
Support: support@discond.ae
