# APISign

Send documents out for legally binding e-signature, and manage the templates
they come from, from inside your editor.

Connects to APISign's hosted MCP server at `https://apisign.io/mcp`. Nothing to
install or self-host.

## Setup

1. Create a free account at [apisign.io](https://apisign.io/?ref=cursor).
2. Go to **Account → API Keys** and create a key. A **Read Only** key exposes
   only the lookup tools; a **Read & Write** key can create and send contracts.
3. Replace `YOUR_APISIGN_API_KEY` in `mcp.json` with your key.

## Tools

**Templates** — `template_list`, `template_get`, `template_create`,
`template_update`, `template_upload`, `template_archive`

**Contracts** — `contract_list`, `contract_get`, `contract_create`,
`contract_update`, `contract_send`, `contract_cancel`

Full reference: [apisign.io/docs/api/mcp](https://apisign.io/docs/api/mcp?ref=cursor)

## Billing

Reading is free. `contract_send` charges your APISign balance per document
sent — see [pricing](https://apisign.io/pricing?ref=cursor).
