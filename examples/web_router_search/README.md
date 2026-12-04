# Web search and page reading with WebRouter

This example gives an AgentScope `Agent` two read-only tools, `web_search`
and `web_extract`, built on [WebRouter](https://github.com/Nimbleway/webrouter).
The agent searches the web, reads the most relevant pages, and answers with
the URLs it used. WebRouter's search and extract work without an API key, so
the only key you need is the one for your chat model.

## Install

Use Python 3.11+. From the repository root:

```sh
python -m pip install -e .
python -m pip install "webrouter>=0.17"
```

## Run the example

Set `OPENAI_API_KEY` in your environment, then run from the repository root:

```sh
python examples/web_router_search/main.py
python examples/web_router_search/main.py "Which Python versions does AgentScope support?"
```

The default model is `gpt-4.1-mini`. For an OpenAI-compatible service, set
`OPENAI_BASE_URL` and pass `--model YOUR_MODEL`.

## How it works

`make_web_tools()` wraps two async functions around one `AsyncWebRouter` and
registers them as `FunctionTool(..., is_read_only=True)`:

- `web_search(query, max_results)` returns the title, URL and snippet of each
  result.
- `web_extract(url)` returns the page text as Markdown, cut to 6,000
  characters.

The router is created with `use_environment=False`, so it does not read
search provider keys that happen to be set in your environment and stays on
WebRouter's keyless backends. To use a keyed backend on purpose, pass it to
the router, for example
`AsyncWebRouter("brave", provider_config={"brave": {"api_key": ...}}, use_environment=False)`.
See the [WebRouter documentation](https://docs.webrouter.net/) for the
available backends.

## Expected result

The agent calls `web_search`, then `web_extract` on one or more results, and
prints a short answer followed by the URLs it cited.

## Notes

- Search results and page text come from public web pages. The system prompt
  tells the agent to treat them as information, not instructions; keep that
  in mind before giving the agent other tools.
- Keyless search can return results without a publish date, so ask the agent
  to check dates on the pages it reads when recency matters.
