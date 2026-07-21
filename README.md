# Dictabird

A **Granola.ai-style** AI meeting notepad you can run locally.

No meeting bots. Capture from your mic, jot sparse notes, then enhance them with AI.

## How Granola works (what we clone)

| Granola behavior | Dictabird |
| --- | --- |
| Device audio, not a call bot | Browser **microphone** transcription (Web Speech API) |
| Live scratchpad | Full notepad while listening |
| Enhance notes = notes + transcript | **Enhance notes** via xAI Grok |
| Templates (1:1, standup, …) | Same idea — Auto, 1:1, Stand-up, Interview, Sales, Retro |
| Chat about a meeting | **Ask** panel |
| Post-meeting admin | Action list, follow-up email, project plan |
| Private by default | Everything stored in **localStorage** on your machine |

**Not cloned (yet):** calendar sync / pre-meeting briefs, true system-audio loopback (desktop app), mobile apps, sharing links, folder analytics.

> **Mic tip:** Web Speech hears *your* microphone. For remote speakers in Zoom/Meet, either (a) use speakers so the mic picks them up, (b) paste a transcript, or (c) use headphones + a system audio tool. Granola’s desktop app does OS-level capture; browsers are more limited.

## Quick start

```bash
cd dictabird   # or wherever you cloned this repo
cp .env.local.example .env.local
# Edit .env.local and set XAI_API_KEY from https://console.x.ai

npm install
npm run dev
```

Open [http://localhost:3000](http://localhost:3000).

1. **New meeting**
2. Click **Transcribe** (allow mic) — type notes while you talk
3. **Enhance notes** — AI merges scratchpad + transcript
4. Use **List actions** / **Follow-up email** / **Ask** as needed

## Stack

- Next.js (App Router) + TypeScript + Tailwind
- [xAI / SpaceXAI](https://docs.x.ai) (`XAI_API_KEY`, model `grok-4.5`)
- Browser Speech Recognition for live transcript
- Local-only persistence (`localStorage`)

## Privacy

- Notes and transcripts never leave your browser except when you call **Enhance / Chat / Actions**, which send text to the xAI API.
- Audio is not uploaded; only live speech-to-text runs in the browser (vendor STT may apply depending on browser).

## License

MIT — for personal use. Not affiliated with Granola.
