# NestTrack

Plugin that connects agents to [NestTrack](https://nesttrack.io), the real estate CRM, through NestTrack's hosted [Model Context Protocol](https://modelcontextprotocol.io/) server.

Ask about your day, deals, appointments, clients and follow-ups; add to-dos, notes and appointments; and plan your short-form videos.

## Install

1. Open **Plugins** and search for **NestTrack**.
2. Click **Install**, then sign in to NestTrack and press **Allow**.

Or run `/add-plugin nesttrack` in chat.

## MCP

```json
{
  "mcpServers": {
    "nesttrack": {
      "type": "http",
      "url": "https://mcp.nesttrack.io/mcp"
    }
  }
}
```

Auth is OAuth 2.1 with PKCE through NestTrack sign-in. NestTrack supports dynamic client registration, so there is no client ID or API key to configure. Each agent signs in with their own NestTrack account and only sees their own data. Access can be removed any time from NestTrack: Profile > Settings > Integrations > Disconnect.

## What agents can do

| Category | Tools |
| --- | --- |
| To-dos | `get_todos`, `add_todo`, `update_todo`, `delete_todo` |
| Deals | `get_deals` |
| Calendar | `get_appointments`, `create_appointment`, `update_appointment`, `cancel_appointment` |
| Clients | `get_clients`, `get_client`, `add_client`, `update_client`, `add_client_note`, `get_follow_ups`, `get_signals` |
| Daily briefing | `save_briefing` |
| Video planning | `start_content_plan`, `save_content_profile`, `save_content_plan`, `get_content_plan`, `update_content_video`, `start_video_edit` |
| Website | `save_website_draft` |

## Try asking

- "What's on my plate today?"
- "Which deals close this month?"
- "Who do I need to follow up with?"

## Docs

- Website: https://nesttrack.io
- Server URL: https://mcp.nesttrack.io/mcp
- Support: hi@nesttrack.io
