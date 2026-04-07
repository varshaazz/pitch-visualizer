# 🎬 Pitch Visualizer

> **Challenge 2** — Transform narrative text into a multi-panel AI-generated visual storyboard.

## What It Does

The Pitch Visualizer ingests a block of narrative text (3–8 sentences), breaks it into logical scenes, uses **Claude** to engineer rich, visually descriptive image-generation prompts for each scene, then calls an image-generation API to produce a coherent visual storyboard displayed as a dynamic HTML page.

### Key Features

- **Narrative segmentation** — NLTK sentence tokeniser groups text into 3–8 scenes
- **LLM prompt engineering** — Claude transforms plain scene text into vivid, artistic image prompts
- **6 selectable visual styles** — Cinematic, Digital Art, Watercolour, Comic Book, Photorealistic, Minimalist
- **Style consistency** — Each panel's prompt includes the same style tag, maintaining a cohesive aesthetic
- **Dynamic panel-by-panel UI** — Panels appear as each image completes; no waiting for the full batch
- **Multi-provider image generation** — DALL-E 3 → Stability AI → SVG placeholder (automatic fallback)

## Tech Stack

- **Narrative segmentation** — NLTK
- **Prompt engineering** — Claude API (`claude-opus-4-6`)
- **Image generation** — OpenAI DALL-E 3 (primary) / Stability AI Ultra (secondary) / SVG placeholder (fallback)
- **Web interface** — Flask + Jinja2 + vanilla JS

## Prerequisites

- Python 3.9+
- An **Anthropic API key** (required — for prompt engineering)
- An **OpenAI API key** OR **Stability AI API key** (optional — for real images; SVG placeholders are used otherwise)

## Setup

```bash
# 1. Enter the project directory
cd pitch_visualizer

# 2. Create and activate a virtual environment
python -m venv .venv
source .venv/bin/activate   # Windows: .venv\Scripts\activate

# 3. Install dependencies
pip install -r requirements.txt

# 4. Set API keys
export ANTHROPIC_API_KEY="sk-ant-..."      # Required
export OPENAI_API_KEY="sk-..."             # Optional (for DALL-E 3)
export STABILITY_API_KEY="sk-..."          # Optional (for Stability AI)
```

> **Note:** If neither `OPENAI_API_KEY` nor `STABILITY_API_KEY` is set, the app generates styled SVG placeholder tiles so you can still evaluate the full pipeline (segmentation + prompt engineering) without image API costs.

## Running

```bash
python app.py
```

Open **http://localhost:5001**, paste your narrative, choose a visual style, and click **Generate Storyboard**. Panels appear one by one as each image is generated.

### Example Narrative

```
A young engineer named Priya joined the company during a difficult quarter.
She immediately noticed that customer onboarding took three painful weeks.
By building a self-service portal, she cut that to just three days.
Customer satisfaction scores jumped by forty percent.
The board recognised her achievement and promoted her to Head of Product.
Today, her platform serves over two million users worldwide.
```

## Project Structure

```
pitch_visualizer/
├── app.py                  # Flask application + background job runner
├── text_segmenter.py       # NLTK-based narrative → scenes
├── prompt_engineer.py      # Claude-powered prompt refinement
├── image_generator.py      # Multi-provider image generation
├── templates/
│   └── index.html          # Dynamic storyboard UI
├── static/
│   └── style.css
├── outputs/                # Generated images (auto-created)
└── requirements.txt
```

## Design Decisions

### 1. Claude for Prompt Engineering
Simply feeding a raw sentence to an image model produces generic results. Claude is instructed to add:
- Scene composition, lighting, and mood descriptions
- Character details inferred from context
- Camera angle / artistic framing

This dramatically improves image quality and narrative coherence.

### 2. Style Consistency
Every engineered prompt has the same style tag appended (e.g., *"cinematic photography, dramatic lighting, 4K"*). This ensures all panels share a visual language, making the storyboard feel like a coherent production.

### 3. Intensity-Aware Pipeline
Panels are generated in parallel threads and appear progressively in the UI — the user sees value immediately rather than waiting for all images.

### 4. Graceful Degradation
The image generator tries DALL-E 3, then Stability AI, then falls back to deterministic SVG tiles. This means the demo always runs end-to-end, even without image API credentials, making it easy to evaluate the core intelligence of the pipeline.
