# audit-post-quantum

Audit an app for post-quantum readiness, from its live endpoints, its code and config, or both. It reads, measures and reports. It changes nothing.

It answers questions such as:

- Are my sites ready for the Chrome certificate change on 15 March 2027?
- Does my app already use post-quantum key exchange, on every connection or only at the front door?
- Where does my app depend on public-key cryptography, who can change each use, and how fast?
- What do I answer to a customer's questionnaire about post-quantum migration?

## What it looks at

| Area | What it checks |
|------|----------------|
| Key exchange | What is negotiated when a modern client offers a post-quantum hybrid, on each hostname the app serves or calls, and what the app's own outbound calls can offer |
| Certificates | The chain as served, the key type of every authority in it, expiry against any published date, a second certificate served to other clients |
| Signatures and tokens | Who signs, who verifies, how the verifier gets the key, what is hard-coded or pinned |
| Data encrypted to a key pair | Wrapped keys, backups, files and how long they must stay private |
| Ability to change | Frozen lists, pinned keys, fixed sizes, stale runtimes and base images, checks that are switched off |

It sorts the result by what the owner has to do: now, to plan, to watch, already fine, and could not verify. It keeps three levels of certainty apart: a published dated decision, a recommendation, and inference.

## Use it in Claude Code

```bash
git clone https://github.com/vulk-corp/audit-post-quantum ~/.claude/skills/audit-post-quantum
```

Then ask, for example:

```
Are example.com and app.example.com ready for the Chrome certificate change in March and for post-quantum encryption? They're ours.
```

```
Run a post-quantum readiness audit on this repo. It is live at https://app.example.com.
```

Live measurements use the bundled `scripts/tls_probe.py`, which needs Python 3.8+ and OpenSSL 3.5 or later to test post-quantum hybrids. On macOS the system `openssl` is LibreSSL and cannot test them: `brew install openssl@3`, and the script finds it. The script first checks what its own OpenSSL can do, and reports "cannot test" instead of "unsupported" when it cannot.

You can also run the probe on its own:

```bash
python3 scripts/tls_probe.py example.com --on 2027-03-15
```

## Or copy-paste

Open [SKILL.md](SKILL.md) and paste the content into your AI builder tool. Without a terminal it works from your code and gives you the live checks to do yourself in a browser.

## What is inside

| File | What it is |
|------|------------|
| [SKILL.md](SKILL.md) | The audit method: principles, primitives, how to judge, how to report |
| [references/landscape.md](references/landscape.md) | Dated snapshot of standards, published deadlines and what supports what, with sources. It goes stale fast, and the skill tells the agent to confirm at the source |
| [references/probing.md](references/probing.md) | How to measure a live app, with manual commands and browser checks |
| [references/where-to-look.md](references/where-to-look.md) | Where public-key cryptography tends to hide |
| [scripts/tls_probe.py](scripts/tls_probe.py) | Read-only TLS probe: key exchange, protocol versions, certificate chains |

## Part of the production-audit collection

| Skill | What it audits |
|-------|---------------|
| [audit-secrets](https://github.com/vulk-corp/audit-secrets) | API keys in client code, database security rules, data over-exposure |
| [audit-access](https://github.com/vulk-corp/audit-access) | Authentication, unprotected routes, IDOR, input validation, roles |
| [audit-costs](https://github.com/vulk-corp/audit-costs) | AI spending caps, hosting limits, per-user rate limits, spam protection |
| [audit-monitoring](https://github.com/vulk-corp/audit-monitoring) | Error handling, monitoring, uptime alerts, backups, version control |
| [audit-legal](https://github.com/vulk-corp/audit-legal) | Privacy policy, code ownership, copyleft dependencies |
| [audit-code-quality](https://github.com/vulk-corp/audit-code-quality) | File sizes, god components, duplicated logic, naming, structure |
| [audit-post-quantum](https://github.com/vulk-corp/audit-post-quantum) | Key exchange, certificate chains and browser deadlines, tokens and signatures, data encrypted to a key pair, ability to change |

Built by [BWORLDS](https://www.bworlds.co).

## License

MIT
