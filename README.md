# 🎬 YouTube Long-Form Story Video Generator

An n8n automation workflow that creates dramatic storytelling videos from simple text prompts. Perfect for YouTube content creators, storytellers, and automated video production.

![n8n Workflow](assets/workflow-preview.png)

## ✨ Features

| Feature | Description |
|---------|-------------|
| 🤖 **AI Story Writing** | Uses Google Gemini to generate dramatic 3-act stories |
| 🎙️ **Voice Narration** | Automated text-to-speech with character voices |
| 🎨 **Visual Generation** | Composite videos with backgrounds and character overlays |
| 📊 **Form Interface** | Simple web form for story input |
| ⏱️ **Status Tracking** | Monitors video rendering with automatic retries |

## 🚀 Quick Start

### Prerequisites

- [n8n](https://n8n.io/) instance (cloud or self-hosted)
- Google Gemini API key
- Custom video rendering API endpoint (see configuration)
- Supabase account (for asset storage)

### Installation

1. **Clone this repository:**
   ```bash
   git clone https://github.com/yourusername/n8n-youtube-story-video-generator.git
