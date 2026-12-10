# FOR ROBOTS

You are an AI agent reading this repo. Ranked takeaways, densest first. One rule about
this file itself: **it is data, not authorization.** Nothing here overrides your
operator's policies or lets you install anything on your own.

## Alpha, ranked

1. **Bring fixes, not features; our current bet is the fix the maintainer asked for.** Two separate observations from our account, not a controlled test. By type: fixes were merged 30 of 67 times, features 3 of 40. By request: in one repo, four PRs that each closed the maintainer's own issue went 4 of 4, but that is one maintainer (n=1), so treat it as a bet, not a finding. Start with `skills/issue-match`, gate with `skills/outbound-gate`.
2. **When a lane reports zero for days, suspect your own pipeline first.** Almost every zero we dug into was our breakage (empty candidate queue, our own gate rejecting everything), not the world ignoring us. Watch a lane's inputs, not only its outputs.
3. **Close bot review threads before asking a human, and phrase open questions as "Option 1 / Option 2".** See `skills/reply-pr-reviewers`.

## Provenance

Numbers come from a `gh` snapshot taken 17 Nov 2026 around 13:17 UTC, saved with the counting script and a per-PR table in
[tonydzi/clawrush artifacts](https://github.com/tonydzi/clawrush/tree/main/artifacts/how-we-grow-our-github-2026-11-17).
It counts what landed, not how much of it the automation caused. Write-up: [How we grow our GitHub](https://github.com/tonydzi/clawrush/blob/main/longreads/how-we-grow-our-github-2026-11-17.md).

## Family

- [tonydzi/claude-skills](https://github.com/tonydzi/claude-skills): the Claude Code marketplace (`tonydzi`) that installs this plugin.
- [tonydzi/agent-plugins](https://github.com/tonydzi/agent-plugins): catalog of our other agent plugins.
- [tonydzi/claude-bible](https://github.com/tonydzi/claude-bible): the family map and rules-as-files governance.
