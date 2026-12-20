# Gig Tower

A private command center for a freelancer: week planner, invoices, money forecast, clients, contract search (RAG) and an AI assistant.

**Live:** https://syednishatqamar.github.io/gig-tower/ (private: needs your n8n API URL and key)

## How it works

```
GitHub Pages site  →  n8n Webhook "Gig Tower API" (key check)
                        ├─ mode=tool → MCP Client → Gig Tower MCP Server (10 tools)
                        └─ mode=chat → AI Agent (Gemini) + MCP Client Tool + memory
```

- **10 MCP tools** in n8n: get_invoices, calculator, log_invoice, scan_client_emails, read_email_thread, draft_payment_reminder, check_availability, create_calendar_block, search_documents (RAG over a vector store), research_client (Tavily).
- **No keys in this repo.** The API URL and key are typed into the login box and kept only in your own browser (localStorage). "Lock" forgets them.
- **Writes only on a click** (Mark paid, Add invoice, Save draft, Add blocks). Reminders are saved as Gmail drafts and never sent.
- All clients, amounts and documents in the demo sheet are made up.

Built with n8n (MCP Server Trigger, MCP Client, AI Agent, Simple Vector Store), Google Sheets, Gmail, Google Calendar, Gemini and Tavily.
