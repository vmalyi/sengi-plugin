# Sengi

Sengi finds candidates for recruiters inside the AI assistant they already use. The recruiter pastes a role brief, for
example a senior backend engineer in Berlin with five years of Go and payments experience. Sengi searches professional
profiles and public pages and returns a ranked long list on a page the recruiter can share. Next to each person, Sengi
shows every must-have and whether the evidence confirms it, leaves it open, or conflicts with it. The open points become
questions for the first call.

Sengi helps the recruiter decide. It never decides who gets hired, and it never contacts a candidate.

This repository holds configuration only: it points your assistant to Sengi's hosted MCP server. It contains no server
code, and nothing runs on your machine.

## Connect

| | |
|---|---|
| Server URL | `https://mcp.sengi.ai/mcp` |
| Transport | Streamable HTTP |
| Sign-in | OAuth 2.1 in the browser, with your own Sengi account. No API key goes into this configuration. |
| Official MCP Registry | `ai.sengi/sengi` |

Any assistant that supports remote MCP servers can add the URL above. The files here package it for some of them:

- `mcp.json` and `plugin.json`: the Agent Plugins v1 format (Hermes and other agents).
- `gemini-extension.json`: Gemini CLI. Install with `gemini extensions install https://github.com/vmalyi/sengi-plugin`.

## Cost

Sengi is paid with prepaid credits. Every new workspace gets free credits to start. Sengi shows the estimate before a
search starts, and the search starts only after you confirm it.

## Website and support

Sengi: https://sengi.ai/?utm_source=registry&utm_medium=listing&utm_campaign=github-repo. Questions: viktor@sengi.ai.

## License

The configuration files in this repository are under the MIT License. The Sengi service has its own terms on the website.
