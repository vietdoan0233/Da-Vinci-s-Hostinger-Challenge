# Unmasked

Our entry for Hostinger's "Decode the Noise" challenge at Junction. Unmasked opens a panel next to a social media post and shows which manipulation techniques the post uses, how bot-like its author is, and who else posted the same thing.

It works on Bluesky posts, YouTube videos, any other web page, and pasted text. Bluesky gets the full analysis. For the other sources there is no account history, so the bot and similar-post sections say "not enough data" and only the technique check runs.

## How it works

- **Techniques:** the post text goes to an LLM through the Hostinger AI Router, which labels it with the 20 text techniques from SemEval-2021 Task 6. The output is validated against that fixed list. If the router is unset or failing, a smaller backup detector covers six of the techniques.
- **Bot score:** built from the author's Bluesky post history, account age and follower counts (`app/bot_score.py`).
- **Similar posts:** Bluesky search plus word-shingle overlap. No embeddings or vector database.
- **Other links and YouTube captions:** fetched through the Oxylabs Web API, because YouTube blocks transcript requests from the VPS.
- **Cache:** one SQLite file, so repeat views don't spend LLM credits.

The backend is a single FastAPI process. The front end is one static page with a shared `panel.js` and no build step. The same panel runs inside a Chrome extension (Manifest V3 side panel), so it can sit beside the post you're reading. More detail and the reasoning behind each choice are in [ARCHITECTURE.md](ARCHITECTURE.md).

## Run it locally

Needs Python 3.12.

```bash
pip install -r requirements.txt
cp .env.example .env   # fill in the keys you have
uvicorn app.main:app --reload --port 8000
```

Open http://localhost:8000. Without `AI_ROUTER_*` or `ANTHROPIC_API_KEY` set, the technique check is unavailable. Without `OXYLABS_WEB_API_KEY`, YouTube and general web links won't load.

To deploy, `compose.yml` builds the image from this repo and puts it behind Traefik for HTTPS on the domain set in `DOMAIN`.

## Chrome extension

Load the `extension/` folder unpacked from `chrome://extensions` (Developer mode on). Then open a Bluesky post or YouTube video and click the toolbar button, or select text on any page, right-click and choose "Unmask this text". See [extension/README.md](extension/README.md).

## Tests and accuracy

```bash
pytest
```

The `eval/` scripts measure each detector: copy detection on edited texts, bot-likeness on 120 labelled accounts, and techniques against the SemEval-2021 Task 6 test set. Results go to `eval/results.json`, and the app shows them at `/metrics.html`. See [eval/README.md](eval/README.md).
