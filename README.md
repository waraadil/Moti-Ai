<div align="center">

<img src="docs/banner.svg" alt="Moti AI — WhatsApp chat analysis you run yourself" width="900" />

# Moti AI

**Personal conversation intelligence for your own exported WhatsApp chats.**

Moti AI reads a chat export **you** create and keep, learns how each person communicates, builds evidence-backed memories about a contact, and drafts replies in your own voice for you to review.

[**Live app**](https://moti-ai-flax.vercel.app) · [What you can do](#what-you-can-do) · [Analysis engine](#analysis-engine) · [Privacy](#privacy--safety) · [FAQ](#faq) · [Tech](#tech)

![Next.js 16](https://img.shields.io/badge/Next.js-16-000000?style=for-the-badge&logo=nextdotjs&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=for-the-badge&logo=typescript&logoColor=white)
![Supabase](https://img.shields.io/badge/Supabase-Postgres-3ECF8E?style=for-the-badge&logo=supabase&logoColor=white)
![Postgres + RLS](https://img.shields.io/badge/Postgres-RLS-4169E1?style=for-the-badge&logo=postgresql&logoColor=white)
![License GPLv3](https://img.shields.io/badge/License-GPLv3-3DA639?style=for-the-badge&logo=gnu&logoColor=white)

</div>

<p align="center">
  <img src="docs/signin.webp" alt="Moti AI sign-in screen" width="820" />
  <br />
  <sub>Sign in — your chats stay in your own workspace</sub>
</p>

## What is Moti AI?

Moti AI is a private analysis workspace for WhatsApp chats that you export yourself. You add a contact, upload a `.txt` chat export, confirm which participant is you, and Moti AI builds the picture from there: how each person writes, what has been discussed, what has been promised, and what changed since the last time you imported.

**What this is not:** it does not connect to WhatsApp, does not read your messages in any other way, and never sends anything on your behalf. There is no live automation, by design.

**Import is two steps, on purpose.** Moti AI reads the export, then shows you every participant and asks which one is you. Messages are written only after you confirm — and the contact association can be corrected at that point. Getting this wrong would permanently mislabel every message, because stored messages are immutable.

## What you can do

### Read a chat export

- Upload a WhatsApp `.txt` export from Android or iOS; DMY and MDY dates are both supported.
- Preview exactly what was parsed before writing anything to the database.
- Confirm participants and map them to contacts after upload.
- Duplicate files are detected before upload; re-importing already-stored messages stays idempotent.
- Group exports are rejected outright instead of being mis-attributed.

### Understand the conversation

- Per-participant communication profiles: tone, formality, emoji rate, message length, casing, punctuation habits and openers.
- Conversation understanding: topics, plans, questions, open threads and important details.
- Evidence coverage and confidence, so you can see when there is not enough data to say something.
- Temporal changes on the next import — what is new, what changed and which plans moved, shown as **Since last analysis**.

### Build memories with receipts

- Durable facts are extracted as memories: dates, people, preferences and commitments.
- Every memory is tied to the messages that support it. A memory cannot exist without evidence.
- Direct quotes are separated from inferences — citations carry a status of direct, inferred or user-asserted.
- Correct or archive any memory from the contact page, keeping a pointer to what it replaced.
- Speculation, negations, questions and hearsay are filtered and reported instead of being stored.
- Memories are versioned, never overwritten, and duplicate facts are recorded as already known.

### Draft replies in your voice

- Generates up to three reply suggestions, each with its own tone and rationale.
- Grounded in the conversation and confirmed memories — not invented commitments.
- Learns from your feedback: accepted, edited and discarded drafts shape future suggestions.
- Safety screening rejects forbidden phrasings and any draft that cites a memory it was not given.
- Drafts stay in the app for review. You copy a reply into WhatsApp yourself; no button sends anything.

### Away mode

- Set availability windows and per-contact permissions: draft-only or silent.
- Every prepared reply starts pending and needs your approval before it can move forward.
- A return summary shows what waited while you were away, alongside an activity history.
- The activity log is append-only and carries a disclosure with every prepared reply.
- A closed away window is reported as off, not away.

### Own your data

- **Export** your account data at any time.
- **Delete** a single conversation or everything you own, transactionally — either every row goes or none does.
- Files are removed through a retryable cleanup queue, so a failed file removal stays visible and can be retried.
- Deleting everything anonymises your profile (email removed, display name set to "Deleted account", timezone reset).

## Analysis engine

Moti AI keeps the analysis layer separate from the database and UI, so the same workspace can run with a rule-based analyser or a language model you choose.

| Option | What it does | Key needed |
| --- | --- | --- |
| **Deterministic rule engine** (default) | Real extraction over your messages, with the same validated output shapes. It cannot reason about nuance and is clearly labelled as not a language model. It sends nothing off your machine. | None |
| **Anthropic** | Uses an Anthropic model for analysis and drafting. | Your Anthropic key |
| **OpenAI-compatible** | Works with OpenAI, Gemini, Groq, Mistral, DeepSeek, Together, OpenRouter or any endpoint that speaks `POST /chat/completions`. | Your provider key |
| **Local models** | Ollama and LM Studio run locally with no key and no data leaving your machine. | None |

Every analysis records which provider produced it. Model output is validated with Zod before it can reach storage, and provider errors are scrubbed of secrets before they are shown or logged.

Without a hosted provider, Moti AI still works end to end using the deterministic engine. With a hosted provider, conversation text is sent only to the provider you chose. The honest run result is shown every time: completed, cached, refused or failed with the actual reason.

## Privacy & safety

- **Per-user isolation** — every table has Row Level Security, composite keys tie rows to their owner, and semantic triggers reject cross-contact references even for a privileged connection.
- **Immutable messages** — stored messages cannot be updated, so analysis evidence stays reproducible.
- **Append-only activity** — away-mode activity rows cannot be updated or deleted, even by their owner.
- **Secrets stay server-side** — server environment values live in a `server-only` module; the service-role client cannot be imported into a client component without failing the build.
- **Keys never reach the browser** — provider keys are never returned by an API, printed in diagnostics or stored in analysis output; error bodies are redacted before storage.
- **Honest gaps** — there is no send path anywhere in the codebase, no webhook handler and no Meta app registration. The readiness page reports what is present but never claims a live connection that does not exist.

## Limits

- **No sending, anywhere** — Moti AI has no send path and no WhatsApp automation. Approved replies record intent only.
- **No live WhatsApp connection** — integrations are a capability model, not a running connection. Configuring credentials does not make it report ready.
- **No unofficial WhatsApp clients** — QR pairing and reverse-engineered protocols are refused on principle, because they breach WhatsApp's terms and risk a ban on your number.
- **No group chats** — group exports are rejected rather than attributed by guesswork.
- **No `.zip` uploads** — unzip the archive and upload the `.txt` file inside.
- **Analysis runs synchronously** — a run happens inside the request that triggers it; there is no background queue yet.

## FAQ

<details>
<summary><b>Does Moti AI connect to WhatsApp?</b></summary>

No. Moti AI only reads the export file you upload. It never connects to WhatsApp, never reads live messages and never sends anything on your behalf.

</details>

<details>
<summary><b>Can it send replies for me?</b></summary>

No. There is no send path in the app. Reply drafts are for you to copy into WhatsApp yourself. Away mode prepares replies for review, but approving one records intent — it does not send a message.

</details>

<details>
<summary><b>What do I need to use it?</b></summary>

An account, a contact and a WhatsApp `.txt` export. The deterministic engine works with no AI key at all. To use a hosted language model, connect your own provider key.

</details>

<details>
<summary><b>Which AI providers are supported?</b></summary>

Anthropic, OpenAI, Gemini, Groq, Mistral, DeepSeek, Together, OpenRouter, any OpenAI-compatible endpoint, and local Ollama or LM Studio models. Each analysis records which provider produced it.

</details>

<details>
<summary><b>How does importing work?</b></summary>

Moti AI parses the file and shows a preview. Then it lists the participants and asks which one is you. Nothing is saved until you confirm, and you can fix the contact association at that step. Duplicate files and already-stored messages are detected automatically.

</details>

<details>
<summary><b>Why are group chats rejected?</b></summary>

Group exports do not identify a single clear "you" in the same way one-to-one chats do. Rather than guess and mis-attribute messages, Moti AI rejects group exports with an explanation.

</details>

<details>
<summary><b>Are my messages private?</b></summary>

Your contacts, imports and memories are isolated per account with Row Level Security and ownership-checked database keys. Stored messages are immutable, activity logs are append-only, and provider keys never reach the browser.

</details>

<details>
<summary><b>Can I delete my data?</b></summary>

Yes. You can delete a single conversation or everything you own. Deletion is transactional, queued file cleanup can be retried, and deleting everything anonymises your profile.

</details>

## Tech

| Layer       | Choice                                                                          |
| ----------- | ------------------------------------------------------------------------------- |
| Framework   | Next.js 16 (App Router), React, TypeScript in strict mode                       |
| Styling     | Tailwind CSS 4                                                                  |
| Backend     | Supabase Postgres, Auth and private Storage with Row Level Security             |
| Validation  | Zod at every trust boundary                                                     |
| AI layer    | Anthropic + OpenAI-compatible adapters, local Ollama/LM Studio, deterministic engine |
| Tests       | Vitest unit and database-schema suites                                          |

## License

GPL-3.0 — see [LICENSE](./LICENSE).
