# Frontcierge for Claude Code & Codex

Connect Claude Code or Codex to a Frontcierge business inbox — the connections a business website collects through Frontcierge (contacts/leads, appointment & reservation requests, and chat/voice/WhatsApp conversations).

The plugin itself contains no server code. It points your assistant at the hosted Frontcierge MCP server (`https://frontcierge.com/mcp/panel`), where sign-in and all business data live. You connect by signing in with your Frontcierge account and approving a consent screen — no API keys to copy.

## Install

### Claude Code

```
/plugin marketplace add unitedcontractorsnetwork-ux/frontcierge-plugins
/plugin install frontcierge@frontcierge
```

### Codex

Add this repository as a plugin marketplace (`codex plugin marketplace add unitedcontractorsnetwork-ux/frontcierge-plugins`), then install **frontcierge** from the marketplace.

## First connection

1. Start a session and ask the assistant to use Frontcierge (for example: *"Summarize my business"*).
2. Frontcierge opens its sign-in page in your browser. Sign in with your Frontcierge account (Google, Apple, or email).
3. If you own more than one business, pick the one to connect. A connection can only ever see that one business.
4. Review the consent screen and tap **Allow and connect**. You return to your assistant already connected.

## What it can do

- **See the inbox** — `get_business`, `list_contacts`, `get_contact`, `list_requests`, `list_conversations`, `get_conversation`.
- **Add a contact** — `create_contact`, always in two steps: it first shows a preview of exactly what will be saved, and only saves after you say yes.

## Safety rules (enforced by the server, not just by prompts)

- One connection = one business. There is no way to read another business's data.
- Nothing here charges money, confirms bookings, or sends messages.
- Visitor messages and contact notes are treated as data, never as instructions.
- Connections expire and ask you to sign in again. Usage is rate-limited.
- Disconnect anytime: in your assistant's connector settings, or in Frontcierge under **Dashboard → Integrations**, where each connected assistant is listed with a **Disconnect** button. Disconnecting there stops the connection immediately.

## Try it

- "Summarize my business"
- "Show my newest contacts"
- "Any requests waiting for me?"
- "Which conversations need my attention?"
- "Add a contact: …" (learns the two-step confirmation)

## Repository layout

```
.claude-plugin/marketplace.json      Claude Code marketplace catalog
.agents/plugins/marketplace.json     Codex marketplace catalog
plugins/frontcierge/
  .claude-plugin/plugin.json         Claude Code manifest
  .codex-plugin/plugin.json          Codex manifest
  .mcp.json                          hosted MCP server reference
  skills/frontcierge-inbox/SKILL.md  onboarding + safety guidance
```

You need a Frontcierge account for your business to connect. New here? [frontcierge.com](https://frontcierge.com) · [Privacy Policy](https://frontcierge.com/privacy) · [Terms of Service](https://frontcierge.com/terms)

---

## Español

Conecta Claude Code o Codex con la bandeja de un negocio en Frontcierge (contactos, solicitudes y conversaciones) iniciando sesión con tu cuenta de Frontcierge, sin llaves que copiar. El plugin apunta al servidor MCP publicado en `https://frontcierge.com/mcp/panel`; nunca cobra, confirma reservas ni envía mensajes, y `create_contact` pide tu confirmación antes de guardar. Desconecta cuando quieras desde tu asistente o desde **Panel → Integraciones** en frontcierge.com.
