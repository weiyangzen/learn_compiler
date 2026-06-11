# Research: sources/llvm-project/clang/test/Frontend/backend-attribute-inlining-debug-vs-heuristic.cpp

Source group: `group-005822-cf9227a9e93f`
Grouped report: `Docs/researches/groups/group-005822-cf9227a9e93f_research.md`

## `sources/llvm-project/clang/test/Frontend/backend-attribute-inlining-debug-vs-heuristic.cpp`
Purpose: compares heuristic vs debug-info-based inlining-chain location reporting. Symbols/config: `dangerous`, anonymous namespace helpers, `always_inline_wrapper`. Deps/integration: backend diagnostics choosing between srcloc heuristics and DILocation. Risks/study: line attribution should improve with debug info and remain coherent without it.
