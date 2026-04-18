# ✦ VibeSketch

### Natural Language → Interactive UI Prototypes, Instantly.

<div align="center">

![VibeSketch Banner](https://img.shields.io/badge/VibeSketch-AI%20UI%20Prototyper-blueviolet?style=for-the-badge&logo=data:image/svg+xml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI+PHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0xMiAyTDIgN2wxMCA1IDEwLTV6TTIgMTdsOSA1IDktNXYtN2wtOSA1LTktNXY3eiIvPjwvc3ZnPg==)
![HTML5](https://img.shields.io/badge/HTML5-E34F26?style=for-the-badge&logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-1572B6?style=for-the-badge&logo=css3&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black)
![LLaMA](https://img.shields.io/badge/LLaMA_3.3_70B-00A67E?style=for-the-badge&logo=meta&logoColor=white)
![Figma](https://img.shields.io/badge/Figma-F24E1E?style=for-the-badge&logo=figma&logoColor=white)
![License](https://img.shields.io/badge/License-MIT-green?style=for-the-badge)
![Free](https://img.shields.io/badge/Cost-100%25_Free-brightgreen?style=for-the-badge)

<br/>

**Type a sentence. Get a working UI. Refine it. Export it.**

*No design skills. No coding. No backend. No subscriptions.*

[🚀 Try it Now](#-quick-start) · [📖 How it Works](#-how-it-works) · [🎨 Figma Export](#-figma-export) · [📚 Docs](#-documentation)

</div>

---

## ✦ What is VibeSketch?

VibeSketch is a **Generative AI-powered UI prototyping tool** that converts plain English descriptions into fully working, interactive HTML/CSS/JS prototypes — rendered live in your browser, zero setup required.

You describe the UI. The AI builds it. You refine it. You ship it.

```
"Create a login page with email, password and a glowing sign in button"
                              ↓  2 seconds later
          ┌─────────────────────────────────────┐
          │   ✦  Beautiful Login UI, live in    │
          │      your browser, ready to export  │
          └─────────────────────────────────────┘
```

This is **Vibe Coding** — the new way to prototype. No Figma skills. No HTML knowledge. Just describe and generate.

---

## ✨ Features

| Feature | Description |
|---|---|
| 🤖 **AI Generation** | LLaMA 3.3 70B generates complete HTML/CSS/JS from plain English |
| 🔄 **Refinement Loop** | Iterate on your design with natural language — "make it darker", "add a navbar" |
| 📱 **Device Preview** | Switch between Desktop, Tablet (768px), and Mobile (390px) views instantly |
| 💾 **Prompt History** | Auto-saves last 30 prompts to localStorage — restore any previous design |
| 📤 **HTML Export** | Download your prototype as a ready-to-use `.html` file |
| 🎨 **Figma Export** | Auto-extract design tokens + generate Figma plugin code |
| ⚡ **Quick-Start Chips** | One-click templates for Login, Dashboard, Landing Page, and more |
| 🔒 **Sandboxed Preview** | AI-generated code runs in an isolated iframe — fully secure |
| 🌐 **Zero Backend** | Runs entirely in the browser — no server, no database, no cloud |
| 💸 **100% Free** | No API key, no account, no subscription needed |

---

## 🖥️ Preview

```
┌──────────────────────────────────────────────────────────────┐
│  ✦ VibeSketch          History   Export HTML   Figma Export  │
├─────────────────────────┬────────────────────────────────────┤
│                         │  👁 Preview    </> Code            │
│  🎨 Describe Your UI    │                    🖥  📱  📲      │
│  ┌─────────────────┐    │  ┌──────────────────────────────┐  │
│  │ Type your UI    │    │  │                              │  │
│  │ description...  │    │  │    Your generated UI         │  │
│  └─────────────────┘    │  │    renders here live         │  │
│                         │  │                              │  │
│  [Login] [Dashboard]    │  │                              │  │
│  [Landing] [Contact]    │  └──────────────────────────────┘  │
│                         │                                    │
│  [ ✦ Generate UI ]      │                                    │
│                         │                                    │
│  ✦ Refine               │                                    │
│  ┌─────────────────┐    │                                    │
│  │ Make it darker  │    │                                    │
│  └─────────────────┘    │                                    │
│  [ 🪄 Apply Refinement ]│                                    │
└─────────────────────────┴────────────────────────────────────┘
```

---

## 🚀 Quick Start

### Option 1 — Open Directly (Fastest)
```bash
# Just double-click index.html
# Opens in browser immediately
```
> ⚠️ API calls may face CORS issues when opened as a local file. Use Option 2 for full functionality.

### Option 2 — Local Server (Recommended)

**Python (built-in, no install needed):**
```bash
cd VibeSketch
python -m http.server 8080
# Open http://localhost:8080
```

**Node.js:**
```bash
npx serve .
# Open http://localhost:3000
```

**VS Code:**
- Install the **Live Server** extension
- Right-click `index.html` → Open with Live Server

---

## 🧠 How it Works

```
User types prompt
       │
       ▼
  index.html collects input
       │
       ▼
  app.js builds messages array
  [system prompt + user prompt]
       │
       ▼  HTTP POST
  Groq API → LLaMA 3.3 70B
       │
       ▼  Raw HTML/CSS/JS response
  extractHTML() strips markdown fences
       │
       ▼
  Sandboxed iframe renders the UI
       │
       ▼
  User refines → full conversation
  history sent → AI updates design
       │
       ▼
  Export as HTML or Figma tokens
```

### The Refinement Loop — Multi-turn Conversation

The real magic of VibeSketch is in how refinement works. Instead of regenerating from scratch, we send the **full conversation history** to the AI:

```js
messages = [
  { role: "user",      content: "Create a login page..." },   // original prompt
  { role: "assistant", content: "<html>...full code...</html>" }, // AI's output
  { role: "user",      content: "Make it dark themed" }       // your refinement
]
```

The AI understands the existing design and only applies your changes — preserving everything else. This is the same mechanism that makes ChatGPT remember context across a conversation.

---

## 🎨 Figma Export

VibeSketch auto-bridges your prototype to Figma in two ways:

### Method 1 — Design Tokens (Recommended)
1. Generate any UI
2. Click **Figma Export** → **Design Tokens JSON** tab
3. Download `vibesketch-tokens.json`
4. In Figma, install **Tokens Studio for Figma** (free plugin)
5. Load your file → colors, fonts, spacing sync automatically ✅

### Method 2 — Plugin Runner
1. Generate any UI
2. Click **Figma Export** → **Figma Plugin Code** tab
3. Copy the code
4. In Figma: **Plugins → Development → New Plugin → Run once**
5. Paste and run → frames with Auto Layout + color styles appear ✅

### What gets exported
- ✅ All CSS hex colors → Figma Color Styles
- ✅ Font families & sizes → Figma Text Styles  
- ✅ Border radius values → Design tokens
- ✅ Layout structure → Frames with Auto Layout
- ✅ Watermark + date stamp

---

## 📁 Project Structure

```
VibeSketch/
│
├── index.html              ← Main app (open this)
├── style.css               ← All styles, animations, themes
├── app.js                  ← Core logic: AI, preview, history, export
│
├── figma-plugin/
│   ├── manifest.json       ← Figma plugin config
│   ├── plugin.js           ← Plugin logic (frames, color styles)
│   └── ui.html             ← Plugin UI panel
│
├── samples/
│   ├── login-page.html     ← Sample output: Login UI
│   ├── dashboard.html      ← Sample output: Dashboard UI
│   └── landing-page.html   ← Sample output: Landing Page
│
├── docs/
│   ├── architecture.md     ← System architecture details
│   ├── viva-qa.md          ← Technical Q&A reference
│   └── prompt-guide.md     ← How to write great prompts
│
└── README.md               ← You are here
```

---

## ⚙️ Tech Stack

| Layer | Technology | Purpose |
|---|---|---|
| AI Model | LLaMA 3.3 70B via Groq API | UI code generation |
| Frontend | HTML5, CSS3, Vanilla JS | Application shell & logic |
| Preview | Sandboxed `<iframe>` | Secure UI rendering |
| Persistence | Browser `localStorage` | Prompt history (30 entries) |
| Fonts | Google Fonts (Syne + DM Sans) | Typography |
| Icons | Font Awesome 6 | UI icons |
| Figma | Plugin API + Tokens Studio | Design handoff |
| Server | Python `http.server` / npx serve | Local development |
| Cost | Free | Everything |

---

## 💡 Sample Prompts

Try these to see VibeSketch in action:

```
Create a login page with email and password fields, gradient background,
and a glowing neon Sign In button
```
```
Build a dashboard with a sidebar, 4 stat cards showing revenue/users/orders/
growth, and a bar chart area
```
```
Design a Netflix-style dark homepage with a hero banner, horizontal 
scrollable movie rows, and hover card effects
```
```
Make a pricing page with 3 tiers: Free, Pro ($9/mo), Enterprise ($49/mo) 
with feature lists and a highlighted recommended plan
```
```
Create a dark-themed music player with album art placeholder, song title,
artist name, progress bar, and playback controls
```
```
Build a Twitter/X style feed with a left sidebar, tweet composer with 
character counter, and 5 sample tweet cards with like/retweet buttons
```

---

## 🏗️ System Architecture

```
┌─────────────────────────────────────────────────────────┐
│                      USER BROWSER                        │
│                                                           │
│  ┌────────────────┐   ┌──────────────────────────────┐   │
│  │  Prompt Panel  │──▶│     Groq API                 │   │
│  │  (index.html)  │   │     LLaMA 3.3 70B            │   │
│  └────────────────┘   └─────────────┬────────────────┘   │
│                                     │ HTML/CSS/JS         │
│  ┌──────────────────────────────────▼─────────────────┐  │
│  │         Sandboxed iframe — Live Preview             │  │
│  └─────────────────────────────────────────────────────┘  │
│                                                           │
│  ┌──────────────────┐   ┌─────────────────────────────┐  │
│  │  Prompt History  │   │   Figma Export              │  │
│  │  (localStorage)  │   │   tokens.json + plugin.js   │  │
│  └──────────────────┘   └─────────────────────────────┘  │
└─────────────────────────────────────────────────────────┘
```

---

## 🔒 Security

- AI-generated code is executed inside a **sandboxed iframe** with `allow-scripts allow-same-origin` — it cannot access the parent page's DOM, localStorage, or cookies
- No user data is sent to any server except the prompt text sent to the Groq API for generation
- No accounts, no tracking, no analytics

---

## 📚 Documentation

| Doc | Description |
|---|---|
| [`docs/architecture.md`](docs/architecture.md) | Full system architecture breakdown |
| [`docs/prompt-guide.md`](docs/prompt-guide.md) | How to write prompts that get great results |
| [`docs/viva-qa.md`](docs/viva-qa.md) | Technical Q&A — common questions explained |

---

## 🎓 Academic Information

> **Project Title:** VibeSketch — Natural Language to Interactive UI Prototyping using Generative AI  
> **Domain:** Generative AI · Human-Computer Interaction  
> **Category:** Mini Project · Department of Computer Science  
> **Core Concept:** Vibe Coding — prompt-driven development using LLMs  

### Referenced Research
- Vaswani et al. — *Attention Is All You Need* (2017) — Transformer architecture
- *PrototypeFlow* — Multimodal UI Generation (2024)
- *GUIDE* — Text-to-GUI Systems (2023)
- *FrontendBench* — LLM UI Evaluation (2024)
- *WebBench* — Browser-based Code Generation (2025)

---

## 🤝 Contributing

Contributions are welcome! Here's how:

```bash
# 1. Fork the repo
# 2. Create your branch
git checkout -b feature/your-feature-name

# 3. Make your changes
# 4. Push and open a PR
git push origin feature/your-feature-name
```

Ideas for contributions:
- [ ] Add more quick-start chip templates
- [ ] Dark/light theme toggle for the app shell
- [ ] Add component-level generation (not just full pages)
- [ ] Voice input for prompts
- [ ] Share generated UIs via URL

---

## 📄 License

```
MIT License — use it, build on it, ship it.
```

---

<div align="center">

Built with ✦ by the VibeSketch team · Powered by LLaMA 3.3 · 2025

*If this helped you, drop a ⭐ — it means a lot!*

</div>
