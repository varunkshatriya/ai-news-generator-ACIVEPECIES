# AI News Generator - Activepieces Automation

## Overview

This project is an AI-powered automation workflow built using Activepieces. It automatically fetches the latest Artificial Intelligence news from RSS feeds, processes the news using the OpenRouter API with Llama 3, generates social media content, and sends the generated output through Gmail.

---

## Features

* Fetches latest AI news from Google News RSS feed
* Uses Llama 3 model via OpenRouter API
* Generates:

  * Instagram Reel Scripts
  * LinkedIn Posts
* Sends generated content automatically via Gmail
* Fully automated workflow using Activepieces

---

## Workflow Architecture

### 1. RSS Trigger

Monitors AI news RSS feeds and detects new articles.

### 2. HTTP Request

Sends AI news data to OpenRouter API for AI-generated summaries and content creation.

### 3. Code Processing

Processes and formats AI-generated responses.

### 4. Gmail Integration

Automatically sends generated content through Gmail.

---

## Tech Stack

* Activepieces
* OpenRouter API
* Llama 3
* Gmail API
* RSS Feed Integration
* JavaScript
* HTTP API Requests

---

## Project File

The automation workflow is stored as:

```bash
ai agent.json
```

Import this file into Activepieces to use the workflow.

---

## Setup Instructions

### 1. Clone Repository

```bash
git clone https://github.com/varunkshatriya/ai-news-generator-ACIVEPECIES.git
```

### 2. Import Workflow

* Open Activepieces
* Import the `ai agent.json` workflow file

### 3. Configure API Keys

Replace placeholder API keys with your own:

* OpenRouter API Key
* Gmail Connection

### 4. Run Workflow

Enable the workflow to start automated AI news generation.

---

## Use Cases

* AI Content Automation
* Social Media Automation
* AI News Monitoring
* LinkedIn Content Generation
* Instagram Content Creation

---

## Author

Varun Kshatriya

---

## License

This project is open-source and available for learning and educational purposes.
