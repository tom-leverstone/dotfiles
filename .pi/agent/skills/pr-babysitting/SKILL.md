---
name: pr-babysitting
description: Babysit a pull request on request. Keep CI green, handle routine conflicts and feedback, remind reviewers in Slack, and close out Jira after merge. Not for one-off status checks or reviews.
---

# PR babysitting

Start watching the requested PR. Get context as needed from the PR, linked Jira tickets, or their parents; missing links don't block monitoring. Don't merge, approve, bypass checks, or overwrite unrelated work.

```mermaid
flowchart TD
    Watch["Watch PR and CI"] -->|Idle or off-hours| Wait["sleep in this turn"] --> Watch
    Watch -->|CI red| Repair["Fix, verify, push"] --> Watch
    Watch -->|Conflict| Rebase["Rebase, resolve, push"] --> Watch
    Watch -->|Routine review fix| Fix["Fix, verify, push, reply"] --> Watch
    Watch -->|Needs judgment or auth| Dev["Human in the loop: ask the developer"]
    Dev -->|When unblocked| Watch
    Watch -->|Merged| Done["Close out Jira"] --> Stop["Stop"]
    Watch -->|Closed without merge| Stop
    Watch -. First green .-> Ready["Mark ready if draft"]
    Ready -.-> Clock["Ping pending reviewer after 4 working hours"]
    classDef human fill:#FDE68A,color:#111827,stroke:#A16207;
    class Dev human;
```

- **Tools:** `jj` for version control, `gh` for GitHub, `bk` for Buildkite logs, `slack-vanta` for Slack, and `acli` for Jira. If auth is blocked, name the tool and ask the developer, don't try to improvise around the tool and don't expose credentials. In Obsidian, the Slack CLI fallback is `node scripts/slack-vanta/bin/run.js` from the repo root.
- **Watch:** Keep required checks green on the latest revision. After first green, keep handling conflicts and feedback even if CI turns red again. Ask the developer when a fix or conflict needs judgment.
- **Review:** Fix typos, clarify comments without changing their meaning, and cover agreed behavior through the real code path without mocks. Ask before changing interfaces, component responsibilities, or expected behavior. Flag tests that would need mocks or a production refactor. Bring the review link and the decision needed; reply after pushing a fix.
- **Changes:** Fold routine fixes into the relevant existing `jj` change. Add a change on top only for significant review feedback or work requiring the developer’s judgment.
- **Reminder:** Use the first green timestamp (first observed green if unknown); later red CI or pushes neither reset the clock nor hold the ping. Match each pending GitHub reviewer to Slack and count four working hours: Mon–Fri, 09:00–17:00 in their Slack profile timezone. Ping once per reviewer if the PR is open and review is still pending. Skip if the match or timezone is unknown. On PRs and Slack, say **“Pi, on behalf of <developer name>.”**
- **Wait:** Stay in the same turn. During the developer’s work window, `sleep 600` to `sleep 1800` with a longer tool timeout, then check the PR and due reminders. Off-hours, sleep until the next window without polling or pinging. Use the developer’s stated hours, otherwise Mon–Fri, 09:00–17:00 in their Slack timezone. No status reply just to wait.
- **Resume:** Checkpoint the PR, first green, sent reminders, and blockers outside the worktree. Recheck live state and avoid duplicates. If the session can't keep watching, say monitoring stopped.
- **Stop:** After confirmed merge, move only the completed Jira tickets to Done. Close an affected epic only if all its children are done. Report blocked or unverified updates. If closed without merge, leave Jira unchanged. No reminders after closure.
