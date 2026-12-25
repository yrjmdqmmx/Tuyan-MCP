# Tuyan anonymous MCP

Knowledge **1.3.0** · anonymous, stateless Streamable HTTP at https://tuyansci.cn/mcp

Read tuyan://manifest for versions and hashes. The only tool, tuyan.get_workflow_bundle, accepts exactly operation, visualCategory, outputFormat, locale and knowledgeMajor (1). It rejects additional fields.

| Public resource | Contents |
| --- | --- |
| tuyan://figures/taxonomy/v1 | Figure types and contracts |
| tuyan://journals/index/v1 | All immutable archives through v14, with sources and applicability |
| tuyan://palettes/semantic/v1 | Five palette roles, journal presets and [license notices](licenses/SCIENTIFIC_PALETTES_LICENSES.md) |
| tuyan://journals/style-cards/v1 | 12 design references with palette IDs, guideline URLs and DOIs |

Historical v1 and evidence-bound v2 artifact schemas remain available. Use the [local Skill](https://github.com/yrjmdqmmx/Tuyan-Skill) for project locks, caption checks and editable slide guidance. Never submit research content, project bindings, credentials or generation requests to MCP.

## Acceptance boundary

Use Node.js 24+, npm ci, npm test and npm start in the server distribution. Local tests exercise public knowledge and the read-only /mcp route. Check hosted availability and client discovery separately. The Tuyan monorepo exporter records the source revision and file hashes in distribution.json.
