# AI Web Search [![Awesome](https://awesome.re/badge-flat2.svg)](https://github.com/topics/awesome)

A curated list of AI-powered web search APIs, focusing on the intersection of Large Language Models (LLMs) and web search capabilities, including their features and pricing information.

## Overview

Common use cases:
- 🔍 Web search with LLM summarization
- 💬 LLM chat with web search capabilities
- 🤖 Autonomous web research and report generation

Key aspects covered:
- Launch dates and supported models
- Core features and capabilities
- Token-based pricing
- Search request pricing

## API Services

| Name | Launch Date | Models | Features | Token Price | Search Price |
|------|-------------|---------|----------|-------------|--------------|
| [DeadlockHosting](https://www.deadlockhosting.com/) | 2025-01-30 | DeepSeek-V3, DeepSeek-R1-llama70b | Function calling support, Turn Web Search On/Off | $1.15/1M tokens | Included |
| [Cohere](https://cohere.com/) | 2023-09-21 | Command R+, Command R | Customizable, Multi-language support | $1.50/1M tokens | $1/1K requests |
| [Perplexity](https://sonar.perplexity.ai/) | 2025-01-21 | pplx-7b-online, pplx-70b-online, sonar | Research, Streaming responses | sonar-small: $0.28/1M tokens<br>sonar-medium: $1.80/1M tokens | $5/1K requests |
| [InflectionAI](https://developers.inflection.ai/) | 2024-03-01 | Productivity Pi, Pi 3.0 | No Rate Limit | $2.50/1M input<br>$10/1M output | Included |
| [Kagi FastGPT](https://help.kagi.com/kagi/api/search.html) | 2023-03-26 | Not specified | Private search | $15 USD per 1000 queries | Included |
| [Superhighway](https://superhighway.walls.sh) | 2025-12-01 | Model-agnostic (use with any LLM) | JSON endpoints for /search, /news, /images, /scrape, /research; MCP server (npx -y superhighway-mcp) | Not token-based | Pay per call in USDC via x402 on Base, or free API key |
| [Vend](https://extract.paypercall.dev) | 2026-09-24 | Model-agnostic (returns structured results to any LLM) | JSON endpoints for /web-search (DuckDuckGo), /extract (URL-to-markdown), /domain-info, /links, /table; MCP server; no API keys | Not token-based | 0.0001 XNO per call, feeless via x402 (Nano) |
| [APIClaw](https://apiclaw.biz) | 2026-09-27 | Claude, GPT, Kimi, Qwen, DeepSeek, GLM | Flat-rate OpenAI-compatible AI API | $19–$129/mo | 50 free trial |
| [looot](https://looot.ai) | 2026-09-25 | Model-agnostic (returns structured results to any LLM) | Remote MCP server (https://api.looot.ai/mcp) and REST API; web search, Google SERP, news, URL-to-text, plus company, people and email lookups; price shown before each call, failed calls are free | Not token-based | Pay per call from a prepaid balance (top up from $5), no subscription |
| [SerpBase](https://serpbase.dev) | 2026-05-15 | Model-agnostic (REST & MCP) | 39 endpoints covering Google SERP, social media, e-commerce & web scraping; official MCP server & agent skill | Not token-based | Pay-per-credit ($0.30–$0.50/1k credits), 500 free credits on signup |
| [Impact Relay](https://impact-relay.com) | 2026-10-08 | GPT, Claude, Gemini, Grok, DeepSeek, Qwen, GLM, Kimi | OpenAI-compatible API (https://api.impact-relay.com/v1); adds a web search tool with cited sources to models without built-in search (up to 3 searches per request, on/off per API key); Search MCP server (https://api.impact-relay.com/mcp/search) with web_search, x_search and research tools | Per model: $0.01–$3 input, $0.05–$10 output per 1M tokens; some free models | $7/1K fast searches, $12/1K deep searches |
| [ScrapeBeaver](https://scrapebeaver.com) | 2026-11-13 | Model-agnostic (REST & MCP) | Google Search, News, Images, Videos and AI Overview as JSON; ChatGPT, Gemini and Meta AI answers with the sources they cite; MCP server; failed requests are free | Not token-based | $0.45–$1/1K Google searches, $0.90–$2/1K AI answers; 100 free credits a month |
| [NestDaddy](https://nestdaddy.com/) | 2026-03-27 | Model-agnostic (returns JSON to any LLM) | REST API for web and news search as JSON, remote MCP server (https://mcp.nestdaddy.com/mcp), search widget for your own site | Not token-based | $0.0125 to $0.025 per 1K searches; plans from $5/month with a 7-day free trial |
| [Bing Copilot AI Answers API](https://apify.com/johnvc/bing-copilot-api) | 2026-07-06 | Model-agnostic (REST & MCP) | Unofficial API; returns the answer Bing Copilot gives for a query as JSON, with text blocks and cited sources; remote MCP server for agents | Not token-based | $15/1K queries; less on paid Apify plans |
| [Keenable](https://keenable.ai) | 2026-08-25 | Model-agnostic (returns results to any LLM) | Search and fetch API on its own web index, pages returned as clean markdown; hosted MCP server (https://api.keenable.ai/mcp); Python, TypeScript, Go and Rust SDKs; keyless use is limited per IP | Not token-based | 100K free requests/month with an API key, then $4/1K requests |
| [Firecrawl Search](https://www.firecrawl.dev/search?utm_source=awesome_llm_api_with_web_search&utm_medium=integration) | 2025-01-03 | Model-agnostic (REST & MCP) | Web, news and image search as JSON, with query-relevant excerpts on web results and optional full-page Markdown via scrapeOptions. Location and time filters, hosted MCP server (https://mcp.firecrawl.dev/v2/mcp), SDKs in 9 languages. Keyless use is capped per IP per day | Not token-based | 2 Firecrawl credits per 10 results, plus from 1 credit per scraped result<br>1,000 free credits a month, then plans from $19/month (billed monthly) |
