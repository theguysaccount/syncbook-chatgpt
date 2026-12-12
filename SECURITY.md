# Security Policy

## Reporting a Vulnerability

If you discover a security vulnerability in Syncbook (`https://syncbook.org/mcp/public`) or this repository's plugin/skill manifests, please report it responsibly instead of opening a public issue:

- **Email:** [hello@syncbook.org](mailto:hello@syncbook.org) (subject line: `[SECURITY] syncbook-mcp`)
- **GitHub Security Advisories:** Use the private vulnerability reporting flow in this repository's Security tab (`https://github.com/theguysaccount/syncbook-chatgpt/security/advisories`).

Please include reproduction steps, affected endpoint or file path, and potential impact. We acknowledge reports within 48 hours and coordinate disclosure once a fix is verified.

## Security Architecture

- **Declarative remote MCP manifests:** This repository publishes declarative manifests (`server.json`, `.mcp.json`, `mcp.json`, plugin manifests, and Markdown Agent Skills) pointing to `https://syncbook.org/mcp/public`.
- **Zero-auth public MCP endpoint:** Read and tool calls on this endpoint do not require an API key or account credentials.
- **Privacy Policy:** [https://syncbook.org/privacy](https://syncbook.org/privacy)
