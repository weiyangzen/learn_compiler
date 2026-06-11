# Research: sources/llvm-project/clang/test/Frontend/backend-attribute-inlining-modes.c

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/backend-attribute-inlining-modes.c`
Purpose: mode matrix for `-fdiagnostics-show-inlining-chain` disabled, heuristic, and debug variants. Symbols/config: `bad_func`, `level1/2`, `entry`. Deps/integration: backend warning rendering. Risks/study: ensures no extra notes when disabled and accurate/suggestive notes when enabled.
