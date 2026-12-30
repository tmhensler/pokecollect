PokéCollect shows Cardmarket prices in euros. This adds an optional box below the price history with what the card sells for in the UK, in pounds. We make WhatTrack, where the prices come from, and we built this change with Claude Code.

We saw that you normally work directly on `main` with your own process. Take this as an offer: use it, change it, or close it. Gern auch auf Deutsch.

**How it works**

- **Off by default.** Nothing is sent to us until a user saves their own free WhatTrack API key under Settings → API keys. It is a secret like the others: shown masked, and there is a link to remove it.
- **What is sent.** When a card page is opened: that card's set code, number and language, and its name if the number alone finds too much. No collection data.
- **Display only.** `wert_eur`, the price history and the statistics do not change. There is no migration.
- **No guessing.** A price appears only when set, number and name point to exactly one card. Otherwise there is no box. Cards with a pattern (Poké Ball, Master Ball, …) get no price, because the price of the basic print would be wrong for them.
- **Languages.** English and Japanese cards are covered well, traditional Chinese cards only partly. German, French, Spanish and Italian cards show no box, because we have no prices for them.
- **Label.** Each price says "UK sales" or "Estimate". The box links to our site, which our free plan asks for.
- **Free plan.** 100 requests a day and 10 a minute, with prices that are a day old. Answers are kept in memory for 12 hours, and a reached limit pauses the requests.

**Checked**

- Backend: the whole suite passes against a real PostgreSQL (1685 tests, including the new ones in `test_whattrack.py`).
- Web: `tsc`, `npm run lint`, `check:whatsnew` and `next build` pass.
- Matching: the English, Japanese and traditional Chinese TCGdex cards run through our search and compared with a card list we had checked before. No card got a different match.
- In the app, in German and English, at desktop and phone width: no key, a wrong key, a right key, a German card, and removing the key.
- A few lookups against a test copy of our API.
- Not run: `scripts/gates.sh` itself (no Docker on our machine; we ran pytest and the web steps by hand, not the lock-file check), Gate P, and the `e2e` tests.

**Left to you:** `CHANGELOG.md`, the version and the what's-new text, because they belong to your release process. The commit has no `Built-With` line for the same reason.

One small thing we noticed: the README says MIT, but the repository has no `LICENSE` file yet. Adding one would make that official.

The card images are missing in the screenshots because the test had no internet, and the euro values in them are samples.

![Card page, desktop](https://raw.githubusercontent.com/tmhensler/pokecollect/pr-screenshots/card-Lugia-desktop.png)
![Card page, phone](https://raw.githubusercontent.com/tmhensler/pokecollect/pr-screenshots/card-Bulbasaur-mobile.png)

🤖 Generated with [Claude Code](https://claude.com/claude-code)

https://claude.ai/code/session_01LPYFEye6VBufX6EbbtFtJq
