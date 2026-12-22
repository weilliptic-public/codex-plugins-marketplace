# Weilliptic Codex Marketplace

The Codex plugin marketplace for **Weilliptic Receipts**: AI code provenance on [WeilChain](https://console.weilliptic.ai/dashboard). Every AI-generated code change is cryptographically receipted and persisted on-chain for audit, compliance, and knowledge reuse.

One marketplace lists the plugin for each operating system; install the one for yours:

| Plugin | For | From |
|---|---|---|
| `weilliptic-receipts` | macOS (Apple silicon) | [`codex-receipts-plugin`](https://github.com/weilliptic-public/codex-receipts-plugin) |
| `weilliptic-receipts-windows` | Windows 10 and 11 (x64) | [`codex-receipts-plugin-windows`](https://github.com/weilliptic-public/codex-receipts-plugin-windows) |
| `weilliptic-receipts-linux` | Linux and WSL on Windows (x86_64 and arm64) | [`codex-receipts-plugin-linux`](https://github.com/weilliptic-public/codex-receipts-plugin-linux) |

Each entry is pinned to a release tag of its repository.

## Requirements

- Codex CLI 0.177 or later (plugin hooks). Codex bundled in VS Code may be older; check its version.
- Your Weilliptic wallet, exported from the browser extension as `wallet.wc`, in your Downloads folder (in WSL, your Windows Downloads folder works too), or `WEILLIPTIC_ACCOUNT_FILE` set to its path.
- WSL: install inside WSL (in the WSL terminal); Codex runs there, also for VS Code connected to WSL.
- Windows: PowerShell 7 (Codex runs the hooks in it) and Git for Windows.

## Install

```
codex plugin marketplace add weilliptic-public/codex-plugins-marketplace
```

then, on macOS:

```
codex plugin add weilliptic-receipts@weilliptic-codex
```

or on Windows:

```
codex plugin add weilliptic-receipts-windows@weilliptic-codex
```

or on Linux and in WSL:

```
codex plugin add weilliptic-receipts-linux@weilliptic-codex
```

Start `codex` in a repository and trust the hooks when it asks; `/hooks` lists them. The first session in a repository installs the git hooks. Add `.weilliptic/` to the project's `.gitignore`.

If `codex plugin add` waits without finishing, add `--disable remote_plugin` (it skips fetching OpenAI's remote plugin catalog).

## Moving from the install script

If you installed earlier with `install.sh` (macOS) or `install.ps1` (Windows), remove that install **first**. Both write the same hooks into `~/.codex/hooks.json`, and with the plugin installed too every hook would run twice, recording and debiting twice.

- **macOS:** `mv ~/.codex/hooks.json ~/.codex/hooks.json.before-plugin` (or delete it if it held only these hooks).
- **Windows:** `powershell -ExecutionPolicy Bypass -File $env:USERPROFILE\.weilliptic\codex-receipts-plugin-windows\uninstall.ps1`
- **Linux:** `sh ~/.weilliptic/codex-receipts-plugin-linux/uninstall.sh`

## Update

```
codex plugin marketplace upgrade
```

## Remove

```
codex plugin remove weilliptic-receipts@weilliptic-codex
```

(`weilliptic-receipts-windows@weilliptic-codex` on Windows, `weilliptic-receipts-linux@weilliptic-codex` on Linux.)

## Viewing Receipts

Open the [Codensics](https://codensics.weilliptic.ai) dashboard to view receipted changes, session transcripts and token usage.

## License

Proprietary — Copyright (c) Weilliptic Inc. All rights reserved.
