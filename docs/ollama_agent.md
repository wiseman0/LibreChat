# LibreChat Ollama Agents: Maintaining the Custom Endpoint Fix

This deployment runs LibreChat’s API container against an `ollama` container on the
Docker network. LibreChat v0.8.1 (and earlier) does not pass the Docker hostname to LangChain’s
`ChatOllama`, so agent runs fall back to `http://127.0.0.1:11434` and fail with
`ECONNREFUSED`.  

We carry a tiny patch to bridge that gap. This document explains how to keep the change across
upgrades and how to verify it quickly.

---

## 1. The Patch (What and Where)

- **File:** `packages/api/src/endpoints/openai/llm.ts`  
- **Change:** When LibreChat initializes an OpenAI-compatible endpoint whose name is `ollama`,
  it now derives `llmConfig.baseUrl` from one of:
  - the custom endpoint’s `baseURL` (stripping the `/v1` suffix), or
  - `OLLAMA_API_BASE_URL` / `OLLAMA_BASE_URL` environment variables.
- **Why:** LangChain’s `ChatOllama` reads `baseUrl`; without it, the client defaults to
  `127.0.0.1:11434`.

The repo also contains consistency logging around agent streams; keep that in place because it
provides immediate confirmation when the `baseUrl` wiring regresses.

---

## 2. After Pulling Upstream Updates

Follow this checklist any time you pull fresh LibreChat sources:

1. **Re-apply or confirm the patch**
   ```bash
   # confirm the baseUrl block is still present
   grep -n "baseUrl" packages/api/src/endpoints/openai/llm.ts
   ```
   If the block is missing (or the file was replaced upstream), re-apply this repo’s patch.

2. **Rebuild the API image**
   ```bash
   docker compose build api
   docker compose up -d api
   ```
   Watch for the build to exit without `eslint` errors and ensure the container restarts cleanly.

3. **Sanity-check the logs**
   ```bash
   tail -f logs/debug-$(date +%Y-%m-%d).log
   ```
   Trigger an Ollama-backed agent message from the UI. The debug log should include:
   - `[agents/agent] Ollama model parameters ... baseURL: "http://ollama:11434"`
   - no `Stream processing error ... ECONNREFUSED 127.0.0.1:11434`.

4. **(Optional) Direct container check**
   ```bash
   docker compose exec api node -e "fetch('http://ollama:11434/v1/models').then(r=>r.json()).then(console.log)"
   ```
   Confirms the network path still works independently of LibreChat’s code.

---

## 3. If the Agent Breaks Again

- **Symptom:** API log shows `Stream processing error ... connect ECONNREFUSED 127.0.0.1:11434`.  
  Action: verify the patch in `llm.ts` and rebuild.

- **Symptom:** No `[agents/agent] Ollama model parameters` log entry.
  Action: ensure the additional logging in `api/server/services/Endpoints/agents/agent.js` was not removed.

- **Symptom:** Build fails with TypeScript complaints about `baseUrl`.
  Action: make sure the `Providers` import accompanies the runtime type guard:
  ```ts
  if (typeof endpoint === 'string' && endpoint.toLowerCase() === Providers.OLLAMA.toLowerCase()) { ... }
  ```

---

## 4. Upstreaming / Dropping the Patch

If the LibreChat team adopts this fix (or an equivalent) in a future release:

1. Remove the local block from `llm.ts`.
2. Rebuild and rerun the sanity checks above.
3. Delete this document once upstream coverage is confirmed.

Until then, keeping this small change documented and verified after each upgrade ensures agents
continue to work with Dockerized Ollama.  

Happy upgrading!
