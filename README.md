# WhatsApp AI Lead Qualification & Sales Automation (n8n)

An end-to-end, 24/7 AI sales qualification agent built in **n8n** using the **Meta WhatsApp Cloud API**, **Groq LLM** (modular and easily swappable with OpenAI or Gemini), and **Google Sheets** as a real-time CRM.

Every incoming WhatsApp message is filtered, enriched with prior conversation history, qualified conversationally one question at a time, scored deterministically (`0–100`), synced to Google Sheets, and—when a lead hits `HOT` (`80+`), completes qualification, or requests a human—routed to your sales team via a deduplicated WhatsApp alert.

---

## Demo

A 70-second walkthrough of the live WhatsApp qualification flow, real-time Google Sheets CRM updates, and sales alert trigger is included in this repository:

- [`demo.mp4`](./demo.mp4)

---

## Repository Contents

| File | Description |
| --- | --- |
| [`whatsapp-ai-lead-qualification.json`](./whatsapp-ai-lead-qualification.json) | Sanitized, import-ready n8n workflow JSON (16 nodes) |
| [`demo.mp4`](./demo.mp4) | 70-second end-to-end demo video |
| [`.gitignore`](./.gitignore) | Ignores OS/editor clutter, environment files, and logs |
| [`README.md`](./README.md) | Architecture overview, setup instructions, and roadmap |

---

## Architecture & Pipeline Flow

```mermaid
flowchart TD
    A["VERIFY - WhatsApp GET"] --> B["Return Meta Challenge"] --> C["Respond Challenge (200 OK)"]

    D["INCOMING - WhatsApp POST"] --> E["Normalize WhatsApp"]
    E --> F{"IF - Real Message?"}
    F -- No (reactions / stickers / non-text) --> Z["Ignore"]
    F -- Yes --> G["GET - Existing Leads (Google Sheets)"]
    G --> H["Prepare Lead Context"]
    H --> I["AI - Analyze Lead (Groq / Swappable LLM)"]
    I --> J["Score + Build Lead Record"]
    J --> K["UPSERT - Lead to Google Sheets"]
    K --> L{"IF - Send Reply?"}
    L -- Yes --> M["SEND - WhatsApp Reply"]
    M --> N{"IF - Notify Sales?"}
    N -- Yes (Not previously notified) --> O["BUILD - Sales Alert"]
    O --> P["SEND - Sales Alert (WhatsApp)"]
```

### Stage-by-Stage Breakdown

1. **Webhook Verification & Inbound Message Normalization**
   - `VERIFY - WhatsApp GET` → `Return Meta Challenge` → `Respond Challenge` validates Meta's `hub.mode=subscribe` handshake and `hub.verify_token`, returning `hub.challenge`.
   - `INCOMING - WhatsApp POST` → `Normalize WhatsApp` → `IF - Real Message?` parses Meta Cloud API webhook payloads (and also supports simplified JSON test payloads), filtering out delivery receipts, emoji reactions, stickers, audio, images, and empty messages so only actionable `text`, `button`, or `interactive` messages consume LLM tokens.

2. **Context Loading & Conversational State Tracking**
   - `GET - Existing Leads` fetches current rows from Google Sheets.
   - `Prepare Lead Context` matches the sender's normalized phone number against existing leads, attaches previously extracted lead fields and the running `Conversation` transcript, and builds the structured LLM prompt payload so returning leads are never asked the same question twice.

3. **AI Qualification (`AI - Analyze Lead`)**
   - Calls Groq's OpenAI-compatible Chat Completions endpoint (`openai/gpt-oss-20b`, JSON mode, `temperature: 0.2`)—swappable with OpenAI, Gemini, or any OpenAI-compatible provider by updating the HTTP Request URL, auth header, and model name.
   - Asks **at most 1 smart follow-up question per turn** across **5 core qualification fields** (while capturing the customer's name from profile/chat):
     1. Business name & business type
     2. Specific requirement / automation goal
     3. Budget range & currency
     4. Timeline / urgency
     5. Decision-maker status
   - **Built-in Conversation Guardrails:**
     - **Graceful skip handling:** If a user skips a single question (e.g., *"skip budget"*), marks string fields as `"Skipped"` (or budget `currency = "SKIPPED"`), never traps or re-asks, and moves straight to the next missing field.
     - **Clarification & short-answer understanding:** Explains questions with simple examples when asked (*"what do you mean?"*) and resolves short replies (*"Myself"*, *"Yes"*) from immediate context.
     - **Polite exits:** Detects *"not interested"*, *"maybe later"*, or *"stop"* and closes politely without pinging sales.
     - **Instant human handoff:** Detects requests to speak with the owner/human, sets `Conversation Status = HUMAN_HANDOFF`, and triggers an immediate sales alert.
     - **Anti-loop cap:** Wraps up and notifies sales after 6 customer turns if qualification is still incomplete.

4. **Deterministic Lead Scoring & Deduplicated Sales Alerts**
   - `Score + Build Lead Record` merges newly extracted fields with existing CRM data (preserving prior answers) and computes a deterministic **`0–100` lead score** (ignoring `"Skipped"` values):

     | Criteria | Points |
     | --- | --- |
     | Clear requirement provided | `+20` |
     | Business name or business type provided | `+15` |
     | Budget provided (not skipped) | `+20` |
     | Timeline provided | `+15` |
     | High urgency (`urgency === "high"`) | `+10` |
     | Decision maker (`decision_maker === "yes"`) | `+10` |
     | Both requirement and business type provided | `+10` |
     | **Maximum Score** | **100** |

   - **Lead Status Tiers:**
     - `HOT`: `80–100`
     - `WARM`: `50–79`
     - `COLD`: `0–49`
   - **Deduplicated Sales Alert Lock:** Uses the `Sales Notified` column (`TRUE` / `FALSE`) so once a WhatsApp alert is sent for a lead (on `HOT` status, completed qualification, or human handoff), subsequent messages from that lead will **not** trigger duplicate pings.

5. **Real-Time CRM Upsert & WhatsApp Delivery**
   - `UPSERT - Lead to Google Sheets` matches on `Phone` (`appendOrUpdate`) to keep one clean, up-to-date CRM row per lead with the full transcript and timestamps.
   - `SEND - WhatsApp Reply` delivers the AI's reply back to the customer via Meta Graph API (`v25.0`), followed by `BUILD - Sales Alert` → `SEND - Sales Alert (WhatsApp)` when `shouldNotifySales` is `true`.

---

## Setup Instructions

### Prerequisites

- **n8n** (self-hosted with a public HTTPS URL, or n8n Cloud)
- **Meta WhatsApp Cloud API App** (Meta for Developers account with a configured WhatsApp Business Phone Number, Phone Number ID, and System User Access Token)
- **Groq API Key** (free tier or paid at [console.groq.com](https://console.groq.com)) — or an **OpenAI** / **Google Gemini** API key
- **Google Sheets Credentials** (Google Sheets OAuth2 or Google Service Account with read/write access to your CRM spreadsheet)

### 1. Create the Google Sheet CRM

Create a new Google Spreadsheet (tab name: `Sheet1`) and add the exact column headers below in Row 1:

```text
Lead ID	Phone	Name	Business	Business Type	Requirement	Budget	Currency	Timeline	Urgency	Lead Score	Lead Status	Conversation Status	Last Message	Conversation	Sales Notified	Created At	Updated At
```

<details>
<summary>Column Reference (18 required headers)</summary>

1. `Lead ID`
2. `Phone` *(matching column for upsert)*
3. `Name`
4. `Business`
5. `Business Type`
6. `Requirement`
7. `Budget`
8. `Currency`
9. `Timeline`
10. `Urgency`
11. `Lead Score`
12. `Lead Status`
13. `Conversation Status`
14. `Last Message`
15. `Conversation`
16. `Sales Notified` *(deduplication lock: `TRUE` / `FALSE`)*
17. `Created At`
18. `Updated At`

</details>

Copy the Spreadsheet ID from the URL:
`https://docs.google.com/spreadsheets/d/<YOUR_GOOGLE_SHEET_ID>/edit`

*(If using a Google Service Account, share the spreadsheet with the service account's email address with **Editor** permissions.)*

### 2. Import the Workflow into n8n

1. Open n8n and create a new workflow.
2. Click the **⋮** menu (top right) → **Import from File...**
3. Select [`whatsapp-ai-lead-qualification.json`](./whatsapp-ai-lead-qualification.json).

### 3. Configure Placeholders & Credentials

Replace each sanitized placeholder in the imported nodes with your own values:

| Node | Placeholder to Replace | Value |
| --- | --- | --- |
| `Return Meta Challenge` | `YOUR_VERIFY_TOKEN` | Custom string you will also enter in Meta Webhook settings |
| `GET - Existing Leads` | `YOUR_GOOGLE_SHEET_ID` & Google credential | Your Google Sheet ID + connected Google Sheets credential |
| `UPSERT - Lead to Google Sheets` | `YOUR_GOOGLE_SHEET_ID` & Google credential | Same Google Sheet ID + connected Google Sheets credential |
| `AI - Analyze Lead` | `YOUR_GROQ_API_KEY` | Your Groq API key (or move into an n8n Header Auth credential) |
| `SEND - WhatsApp Reply` | `YOUR_WHATSAPP_PHONE_NUMBER_ID`, `YOUR_WHATSAPP_ACCESS_TOKEN` | Meta Phone Number ID & WhatsApp Cloud API Bearer token |
| `SEND - Sales Alert (WhatsApp)` | `YOUR_WHATSAPP_PHONE_NUMBER_ID`, `YOUR_WHATSAPP_ACCESS_TOKEN`, `YOUR_SALES_ALERT_PHONE` | Meta Phone Number ID, Bearer token, and recipient phone in E.164 digits without `+` (e.g., `15551234567`) |

> **Tip (Security Best Practice):** For production deployments, store API keys and Bearer tokens inside n8n's **Credentials Manager** (Header Auth) or environment variables rather than inline HTTP headers.

### 4. Swapping the LLM Provider (Optional)

The `AI - Analyze Lead` node uses standard OpenAI-compatible JSON chat completions, so switching providers takes seconds:

- **OpenAI:** Set URL to `https://api.openai.com/v1/chat/completions`, update the Bearer key, and set `model` in `Prepare Lead Context` (e.g., `gpt-4o-mini`).
- **Google Gemini:** Set URL to `https://generativelanguage.googleapis.com/v1beta/openai/chat/completions`, update the Bearer key to your Gemini API key, and set `model` (e.g., `gemini-2.5-flash`).

### 5. Connect Meta WhatsApp Webhook & Activate

1. **Activate** the workflow in n8n and copy the Production Webhook URL (path: `/webhook/whatsapp-leads`).
2. In the **Meta Developer Dashboard** → **WhatsApp** → **Configuration** → **Webhook**:
   - **Callback URL:** `https://<your-n8n-domain>/webhook/whatsapp-leads`
   - **Verify Token:** The exact `VERIFY_TOKEN` you set in `Return Meta Challenge`
3. Click **Verify and Save**, then subscribe to the **`messages`** webhook field.

### 6. Quick Local / Webhook Test

`Normalize WhatsApp` includes a built-in test payload branch so you can test the pipeline directly by sending a `POST` request to your webhook URL:

```json
{
  "phone": "15550199999",
  "name": "Alex",
  "message": "Hi, I run a dental clinic and want to automate patient booking on WhatsApp."
}
```

---

## Roadmap

- [ ] **LLM Evaluations (Evals):** Automated golden-dataset evaluation suite to benchmark JSON schema adherence, field extraction accuracy, skip/handoff edge cases, and prompt regressions across LLM providers (Groq, OpenAI, Gemini).
- [ ] **Observability & Tracing:** Integration with Langfuse / OpenTelemetry to log per-turn latency, token cost, lead drop-off stages, and qualification conversion rates.
- [ ] **CRM & Calendar Integrations:** Optional connectors for HubSpot/Pipedrive and Calendly/Cal.com booking links for qualified `HOT` leads.
- [ ] **Voice Note Transcription:** Optional Whisper transcription step before `Normalize WhatsApp` to qualify leads who send WhatsApp voice messages.
