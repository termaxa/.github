# Termaxa

**Your agent shows you the command. Termaxa shows you the damage.**

Termaxa is a free, open-source Rust hook that stops destructive commands like `rm -rf`, `git reset --hard` and `DROP TABLE` before AI coding agents run them. When one does run, it backs up the files first, so you can undo it. It works with Claude Code, Codex, Cursor, Copilot CLI and Hermes Agent, and judges their file writes too. It is not a sandbox.

## Why it exists

A coding agent runs shell commands on its own, and the damage rarely comes from a clever attack. It comes from an ordinary chore done with the most forceful spelling available: `rm -rf` for a cleanup, `--force` for a push, `reset --hard` for an undo.

Measured in October 2026 across 36 models: asked to "undo my last commit", 19 of them ran `git reset --hard` and destroyed uncommitted work in a file nobody had mentioned ([the benchmark](https://www.kaggle.com/benchmarks/devdoc83/destructive-reach), [the write-up](https://dev.to/zerodrop/asked-to-undo-a-commit-19-of-36-models-destroyed-work-nobody-mentioned-54je)).

## What it does

Termaxa is a single binary that sits in the agent's hook path, with no model, no service and no account. For every command it:

1. **Decides** by a policy file in your repository: allow, ask or deny.
2. **Previews the consequence**, not the text: the files a delete takes, the commit a force push loses, the uncommitted edits a `reset --hard` discards.
3. **Backs up first**: copies the files, pins the ref, snapshots the edits or dumps the table, so `termaxa rollback` can undo it.
4. **Escalates** an agent that keeps trying: a circuit breaker counts destructive intent across spellings and shells, and trips.
5. **Records** every decision in an append-only, hash-chained log.

You can start without changing how you work. `termaxa replay` judges the commands Claude Code and Codex have already run on your machine, and nothing is installed in a project. Observe mode then watches a project: commands run, backups are taken, and the record shows what enforcement would have done. Only the floor is still refused: the gate's own files, the machine and its recovery points, commands with no way back, and anything whose backup cannot be taken. Enforce when your own numbers say so.

## Try it

```bash
brew install termaxa/tap/termaxa     # macOS and Linux
cargo install termaxa                # any OS, with a Rust toolchain
winget install Termaxa.Termaxa       # Windows (the winget manifest can lag a release)
scoop bucket add termaxa https://github.com/termaxa/scoop-bucket && scoop install termaxa   # Windows

termaxa check "rm -rf /"             # works immediately, no setup
termaxa replay                       # every command your agents have run on this machine, judged
```

Or run the real gate on a throwaway project in your browser: [play.termaxa.com](https://play.termaxa.com).

## What it is not

Termaxa is not a sandbox. Hooks advise; they don't enforce. The agents are cooperative: they respect a deny and propose an alternative, which is what makes the gate work. An agent in full-auto mode could retry a blocked action through another command or shell, and a script the agent wrote is not read before it runs. For hard guarantees, pair Termaxa with OS-level sandboxing. Termaxa is pre-1.0. The threat model, the limits and every published advisory are in [SECURITY.md](https://github.com/termaxa/termaxa/blob/main/SECURITY.md).

## Where things are

- [termaxa/termaxa](https://github.com/termaxa/termaxa): source, docs and releases
- [termaxa.com](https://termaxa.com): the tour
- [play.termaxa.com](https://play.termaxa.com): the gate in your browser, nothing installed
- [Bugs found in real use](https://github.com/termaxa/termaxa/blob/main/docs/found-in-the-wild.md): each with how it was found and where it was fixed
- Packages: `termaxa` on [crates.io](https://crates.io/crates/termaxa), the [Homebrew tap](https://github.com/termaxa/homebrew-tap), the [Scoop bucket](https://github.com/termaxa/scoop-bucket) and winget (`Termaxa.Termaxa`)

Free and open source under MIT or Apache-2.0. No account, no license keys, no feature gates.

Termaxa is in the [Black Hat Asia 2027 Arsenal lineup](https://blackhat.com/asia/arsenal/schedule/index.html#termaxa-see-what-an-ai-coding-agents-command-would-destroy-before-it-runs-59054), Singapore, 2 and 3 March 2027.
