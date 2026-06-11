# Research: sources/llvm-project/clang/test/SemaCXX/warn-shadow-in-lambdas.cpp

Source group: `group-006082-5406baa9b008`
Grouped report: `Docs/researches/groups/group-006082-5406baa9b008_research.md`

## `sources/llvm-project/clang/test/SemaCXX/warn-shadow-in-lambdas.cpp`
Purpose: exhaustive `-Wshadow`/`-Wshadow-all`/`-Wshadow-uncaptured-local` matrix for lambda captures, parameters, init-captures, nested lambdas, generic lambdas, and C++20 template-parameter interactions. `AVOID` mode distinguishes basic shadow policy from aggressive modes; integration is capture analysis and scope modeling, with many note locations showing exactly when a variable is considered captured vs merely same-named.
