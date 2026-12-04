# LLM Configuration

NEXORA uses OpenAI's GPT-4.1-mini, served through Azure (Azure AI Foundry serverless endpoint), for its agentic interactions (both Buyer and Merchant agents).

## Centralized Configuration

All LLM integrations are centralized in `backend/app/llm.py`. Both the Buyer and Merchant agents get their model from the `get_llm()` factory there, so they share the same configuration. The factory builds a LangChain `ChatOpenAI` client pointed at the Azure endpoint.

## Environment Variables

Set these in your `.env` file:

```env
AZURE_OPENAI_API_KEY=your_api_key_here
AZURE_OPENAI_ENDPOINT=your_azure_openai_compatible_endpoint
AZURE_OPENAI_DEPLOYMENT_NAME=gpt-4.1-mini
```

All three are required outside of tests. The deployment name is the model the client requests.

## Selected Model

We use **`gpt-4.1-mini`** because:
1. It reliably supports LangChain's Pydantic-based structured output and tool calling, which the negotiation tools depend on.
2. It has low latency, which suits autonomous multi-agent negotiations.

## Client Defaults

`get_llm()` defaults to `temperature=0.0`, a 30 second timeout and `max_retries=2` for transient 503/504 errors.

## Testing & Mocking

**Rule: Do NOT call the real LLM API from unit tests.**

The `get_llm()` factory is easy to mock. It is imported locally into each agent's `nodes.py`, so test suites can patch the local symbol:

```python
@patch("app.agents.buyer.nodes.get_llm")
```

This keeps our 246+ offline tests fast, deterministic, and free of network dependencies.

## Error Handling & Failure Behavior

If the LLM fails to generate a response (for example a permanent 404 from an invalid deployment name, or structured output failing completely), the backend API returns an explicit HTTP `502 Bad Gateway`. It will **not** falsely return an HTTP `200 OK`.
