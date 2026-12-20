# agent-sdk

Provider-neutral MoonBit CLI session interfaces (`totto2727/agent-sdk/cli`) with thin adapters for Codex (`src/cli/codex`) and OpenCode (`src/cli/opencode`).

## Scope and rules

- `src/cli` owns only the provider-neutral `Prompt`, `Continuation`, `FinalResponse`, `CliSession`, and `Cli` contracts; do not add provider-specific imports or options to `src/cli`.
- `src/cli/codex` and `src/cli/opencode` are thin provider adapters; shared CLI process lifecycle and cancellation semantics are delegated to `totto2727/agent-core-sdk` (`specs/cli-session-lifecycle.fsl`) via each provider SDK.
- Keep `Continuation` opaque, preserve `Prompt.context_files` caller order, and ensure cancelling `CliSession::prompt` cancels and cleans up the provider process before propagating cancellation.
- Targets are `+wasm+native` with `wasm` preferred; keep source target-neutral and dependencies registry-resolved in `moon.mod` (no local overlays or `moon.work`).
- Keep root `README.mbt.md` physical with `README.md -> README.mbt.md`; package READMEs live at `src/cli/*/README.mbt.md` without aliases. Document public symbols with `///` comments and do not create `CLAUDE.md`.

## Commands

Run from the repository root inside `nix develop` (or `nix develop .#ci` for provider CLI process tests):

- `moon fmt --check` — Verify formatting, including literate READMEs.
- `moon check` / `moon check --target native` — Type-check `wasm` and `native` targets.
- `moon test` / `moon test --target native` — Run tests on `wasm` and `native` targets.
- `moon build --target wasm` / `moon build --target native` — Build both targets.
- `moon -C /tmp check "$PWD/README.mbt.md"` — Validate root README checked examples externally.
- `(cd src/cli && moon test README.mbt.md)` — Validate package README examples (same for `src/cli/codex` and `src/cli/opencode`).
- `moon package --list` — Verify published package files.
