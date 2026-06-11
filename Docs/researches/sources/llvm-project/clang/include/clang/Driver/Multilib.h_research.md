# Research: sources/llvm-project/clang/include/clang/Driver/Multilib.h

Source group: `group-004800-93771277d7f9`
Grouped report: `Docs/researches/groups/group-004800-93771277d7f9_research.md`

## `sources/llvm-project/clang/include/clang/Driver/Multilib.h`
- Purpose: models GCC-style multilib variants and sets, including selection logic and YAML-based configuration.
- Important symbols: `Multilib` stores GCC/OS/include suffixes, flags, optional exclusivity group, and optional error-state message; `custom_flag` declarations allow structured multilib flags with macro defines; `MultilibSet` stores multilibs, `FlagMatcher`s, custom flag declarations, callbacks for include/file paths, and APIs like `processCustomFlags`, `select`, `expandFlags`, `parseYaml`.
- Dependencies/integration: used by `ToolChain` to select platform-specific library/include subdirectories from normalized driver flags.
- Risks: suffix strings must be empty or absolute-like (`/`-prefixed); exclusivity ordering matters; some `Multilib` objects intentionally represent selection failure rather than valid directories.
- Study notes: selection logic combines normalized flags plus regex-like matchers, so the real policy is broader than literal command-line flag equality.
