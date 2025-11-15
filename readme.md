# 🚀 AI Ad Engine — Full Documentation (Foundation, Vision, Roadmap & Architecture)

A complete, structured, future-proof README that includes:

* The problem we are solving
* Vision & purpose of the product
* User journey
* Taxonomy
* Pipeline architecture
* Folder structure (with meaning of every file)
* Future features
* Our fixed foundations (things that never change)
* Developer guide (what file to edit for what)

This README is designed to be the **core document** for the GitHub repository so every collaborator understands exactly how the system works.

---

# 🌍 1. Product Overview

The AI Ad Engine generates **complete, structured, platform-optimized ads** using minimal input (as little as 1–3 words). It uses a multi-step pipeline:

```
User Input
   ↓
Extractor (Grok)
   ↓
Inference + Cleanup
   ↓
Taxonomy Builder
   ↓
Template Selector
   ↓
Prompt Builder
   ↓
LLM (Grok) Generation
   ↓
Post Processing
   ↓
Final JSON Output
```

The system is built so that **the foundation never changes**, only the code does.

---

# 🎯 2. Core Philosophy (NEVER CHANGES)

These 5 foundations define the system forever:

### 1. User input → Extractor FIRST

Always understand user input before generation.

### 2. Taxonomy = Creative Brain

All decisions follow taxonomy fields.

### 3. Dynamic Prompt Builder is the Engine

No hard-coded prompts — everything is dynamic.

### 4. Template Selector always runs

Even if user chooses a template.

### 5. Output is always structured JSON

This ensures stability and scalability.

---

# 👤 3. User Journey (Step-by-Step)

### Step 1 — User Inputs a Product

Example: "vitamin c serum"

### Step 2 — User Selects Options (UI)

* Ad Category
* Platform
* Tone
* Style
* CTA
* Script Length
* Audience (optional)
* Offer (optional)

### Step 3 — System Extracts Meaning (Grok)

Extracted fields:

* benefits
* pain_points
* audience_guess
* product_category

### Step 4 — Taxonomy Builder

Merges user selection + inferred fields.

### Step 5 — Template Selector

Chooses right structure for chosen/auto ad category.

### Step 6 — Dynamic Prompt Builder

Assembles final LLM prompt.

### Step 7 — LLM Generation (Grok)

Returns JSON.

### Step 8 — Post Processing

Cleans, validates, and adds variants.

### Step 9 — Final Output to User

* Hook
* Script
* CTA
* Caption
* Variants

---

# 🧠 4. Taxonomy (Our Brain)

This taxonomy is permanent.

```
ad_category
platform
tone
style
objective
product_name
short_description
benefits
pain_points
audience
offer
script_length
cta_type
auto_inferred_fields
```

### Ad Categories (Templates)

* ugc
* product_demo
* problem_solution
* testimonial
* offer
* story
* comparison
* benefit_focused
* brand_awareness
* retargeting

### Platforms

* tiktok
* instagram
* facebook
* youtube
* linkedin

### Tones

* casual
* energetic
* professional
* luxury
* humorous
* emotional

### Styles

* conversational
* high_energy
* premium
* minimal

### CTA Types

* Shop Now
* Try Now
* Learn More
* Buy Now
* Claim Offer

### Script Lengths

* short
* medium
* long

---

# 🏗 5. System Architecture (Backend + Frontend)

```
Frontend (Next.js) → Backend API → Grok API → Processing → JSON Output
```

### The core internal pipeline:

```
/app/api/extract → extractor.ts → taxonomy.ts → template selector → prompt builder → Grok → postprocess → output
```

---

# 📁 6. Folder Structure (With Explanation)

```
ai-ad-engine/
│
├── README.md
├── .gitignore
├── package.json
├── next.config.js
│
├── src/
│   ├── app/
│   │   ├── page.tsx                 # Main UI screen
│   │   ├── layout.tsx               # Home layout
│   │   ├── api/
│   │   │   ├── extract/route.ts     # POST → Calls extractor + Grok
│   │   │   ├── generate/route.ts    # POST → Final ad generation
│   │   │   ├── taxonomy/route.ts    # GET → Returns taxonomy to UI
│   │   │   └── health/route.ts      # GET → Server health
│   │   └── components/
│   │       ├── InputBox.tsx         # Main input
│   │       ├── CategorySelect.tsx   # Template/category selector
│   │       ├── OutputCard.tsx       # Display output
│   │       └── Loader.tsx           # Loading animation
│   │
│   ├── lib/
│   │   ├── grok-client.ts           # Connections to xAI Grok API
│   │   ├── extractor.ts             # Extract product info from input
│   │   ├── infer.ts                 # Infer missing values
│   │   ├── taxonomy.ts              # Full taxonomy object
│   │   ├── prompt-builder/
│   │   │   ├── basePrompt.ts        # Global system prompt
│   │   │   ├── categoryTemplates.ts # Structures for each ad type
│   │   │   ├── builder.ts           # Final dynamic prompt builder
│   │   │   └── validations.ts       # Safety + rules
│   │   ├── postprocess.ts           # Fix JSON, add variants
│   │   ├── utils.ts                 # Helper functions
│   │   └── constants.ts             # All enums
│   │
│   ├── styles/
│   │   ├── globals.css              # Global styling
│   │   └── theme.css                # Theme styles
│   │
│   └── types/
│       ├── taxonomy.d.ts            # Types for taxonomy
│       ├── output.d.ts              # Types for final output
│       ├── extractor.d.ts           # Types for extractor
│       └── api.d.ts                 # Types for API routes
│
└── public/
    ├── logo.png
    └── icons/
```

---

# 🧩 7. Developer Guide — Which File Does What?

This section is critical.

## **If you want to change the TAXONOMY → edit:**

`/src/lib/taxonomy.ts`

## **If you want to change TEMPLATE STRUCTURE → edit:**

`/src/lib/prompt-builder/categoryTemplates.ts`

## **If you want to change PROMPT → edit:**

`/src/lib/prompt-builder/basePrompt.ts`
`/src/lib/prompt-builder/builder.ts`

## **If you want to change EXTRACTION → edit:**

`/src/lib/extractor.ts`

## **If you want to change INFERENCE → edit:**

`/src/lib/infer.ts`

## **If you want to change VARIANTS or CLEANUP → edit:**

`/src/lib/postprocess.ts`

## **If you want to change UI → edit:**

`/src/app/components/*.tsx`

## **If you want to change API endpoints → edit:**

`/src/app/api/*/route.ts`

## **If you want to change Grok API behavior → edit:**

`/src/lib/grok-client.ts`

---

# 🚧 8. Future Features (Roadmap)

### Phase 1 — Core (Current)

* Text ad generation
* Variants
* Hooks, CTA, captions
* Multi-platform
* Taxonomy-based system

### Phase 2 — Pro

* Brand voice saving
* History
* Multi-language
* Auto-offer detection
* Team collaboration

### Phase 3 — Creative Suite

* Image generation
* Video shot list
* Storyboards
* Voiceover scripts
* Landing page copy

### Phase 4 — Fine-Tuned Model

* Collect user edits
* Train custom model
* Offline inference
* Fast + cheap + unique

---

# 🧩 10. Diagrams (Architecture)

```
User Input
   ↓
[ Extractor ]
   ↓
[ Inference + Cleanup ]
   ↓
[ Taxonomy Builder ]
   ↓
[ Template Selector ]
   ↓
[ Prompt Builder ]
   ↓
[ Grok LLM Generation ]
   ↓
[ Post Processing ]
   ↓
Final JSON Output
```

# 🧩 11. Code Examples

## Example: Grok Client

```ts
export async function callGrok(prompt: string) {
  const res = await fetch("https://api.x.ai/v1/chat/completions", {
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      "Authorization": `Bearer ${process.env.GROK_API_KEY}`,
    },
    body: JSON.stringify({
      model: "grok-1",
      messages: [{ role: "user", content: prompt }],
      temperature: 0.7,
    }),
  });

  return res.json();
}
```

# 🧩 12. Real Prompt Builder Logic

```ts
export function buildPrompt(taxonomy, template) {
  return `Generate a ${taxonomy.ad_category} style ad.
Platform: ${taxonomy.platform}
Tone: ${taxonomy.tone}
Style: ${taxonomy.style}
Audience: ${taxonomy.audience}
Offer: ${taxonomy.offer}
Script Length: ${taxonomy.script_length}
CTA: ${taxonomy.cta_type}

Product: ${taxonomy.product_name}
Description: ${taxonomy.short_description}
Benefits: ${taxonomy.benefits.join(", ")}
Pain Points: ${taxonomy.pain_points.join(", ")}

Use this structure:
${template}

Return JSON:
{
  "hook":"",
  "script":[],
  "cta":"",
  "caption":""
}`;
}
```

# 🧩 13. API Routes

## /api/extract (POST)

```ts
export async function POST(req) {
  const { input } = await req.json();
  const prompt = `Extract product info from: ${input}`;
  const response = await callGrok(prompt);
  return NextResponse.json(response);
}
```

## /api/generate (POST)

```ts
export async function POST(req) {
  const data = await req.json();
  const taxonomy = buildTaxonomy(data);
  const template = selectTemplate(taxonomy);
  const prompt = buildPrompt(taxonomy, template);
  const result = await callGrok(prompt);
  const cleaned = postprocess(result);
  return NextResponse.json(cleaned);
}
```

# 🧩 14. Grok API Instructions

1. Create account at **x.ai**
2. Create API key
3. Add to `.env`:

```
GROK_API_KEY=your_key_here
```

4. Restart server

# 🧩 15. UI Wireframes (ASCII)

## Home Screen

```
+------------------------------------------------+
| Product Input [ vitamin c serum ]              |
|                                                |
| [ Ad Category ▼ ] [ Platform ▼ ]               |
| [ Tone ▼ ]       [ Style ▼ ]                   |
| [ Script Length ▼ ] [ CTA ▼ ]                  |
|                                                |
| Optional: Audience, Offer                      |
|                                                |
|               [ GENERATE AD ]                  |
+------------------------------------------------+
```

## Result Screen

```
+------------------------------------------------+
| Hook: "Your skin will thank you!"              |
|
This README represents:
- What we are building
- How the system works
- Our permanent foundations
- Our exact folder structure
- Developer instructions
- Roadmap

This document ensures we never redesign from scratch — only improve code.

```
