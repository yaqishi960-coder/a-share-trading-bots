# A-Share Trading Bots (Grok-powered)

Automated A-share research and trading-support bots built with Grok, by an individual builder.

## What this project does

A set of role-based bots for short-term A-share trading research, focused on
limit-up ("打板") stock selection within a strict universe:

- **Universe fence:** ChiNext (300/301) and Shenzhen main board (000/001/002/003) only
- **Research bot (Grok via xAI API):** selects up to 5 next-day candidates from the
  day's limit-up pool, each with verifiable reasons — consecutive limit-ups,
  failed-board count, sealed capital, first seal time, theme heat — and a
  0–1 confidence score. No fabricated data: unknown fields are marked as such.
- **Risk review:** code-level hard vetoes (universe fence, position limits,
  circuit breakers, duplicate-order blocking) plus an LLM risk-flag pass that
  lists checkable risk facts per candidate. The LLM has no veto power.
- **Market-environment rating:** daily rating (strong / neutral / weak) from
  limit-up counts, board height and failed-board rate, shadow-recorded and
  scored before it is allowed to influence position sizing.
- **Paper ledger & review loop:** every signal is recorded and scored against
  real next-day market data under multiple exit rules (A/B comparison).
  Strategy conclusions require a 20-trading-day sample.

## Current stage

Paper-ledger and simulation validation only. **No real-money trading.**
Capital preservation comes first: the system must prove itself on paper and
in simulation before any live capital is considered.

## Goals

- Steady monthly compounding rather than one-off gains
- A self-improving weekly review loop: the review bot may only propose
  hypotheses; changes are adopted only after backtesting and human approval

## Notes

Execution is handled by deterministic code with fail-closed validation —
never by an LLM generating orders directly.

---

*Individual project, built and maintained by yaqi shi (@look5cy on X).*
*Built with Grok / GrokBot and the xAI API.*
