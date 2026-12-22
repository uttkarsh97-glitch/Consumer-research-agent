# Consumer research agent
A research agent for consumer investors. Type a company or category, choose a focus, and it returns a one-page brief: what the business does, who pays and why, funding, competitors, traction signals, key risks and five questions for the founders. Every figure links to a numbered source.
## How it works
- Runs as a Claude artifact. It asks Claude, with live web search, to research the company and reply in a fixed JSON template.
- The page renders the brief, numbers the sources, and can export it as Markdown.
- If live search isn't available, it says so and labels the brief as unsourced.
## Choices and trade-offs
- **Trust over speed.** It searches live and cites every figure, and writes "Not found" rather than a plausible guess. That makes it slower, but usable in an investment memo.
- **A fixed template.** Every brief has the same sections, so two companies can be compared side by side.
- **No keys or stored data.** It runs on the viewer's own Claude account, at the cost of reviewers needing to be signed in to Claude for it to work.
- **Safe rendering.** Model output is displayed as plain text, and only web links are allowed as sources.
## What I'd build next
A watchlist mode that tracks hiring, app rankings and funding for a list of companies each week.
