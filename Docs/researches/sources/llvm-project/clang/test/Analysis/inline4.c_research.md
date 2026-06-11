# Research: sources/llvm-project/clang/test/Analysis/inline4.c

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inline4.c`
Purpose: ensures inlining a callee does not discard caller block-expression bindings that still carry semantic information. Important symbols are `g(int)` and `f(int)`, especially the `if (1 && g(a))` comment about an `UndefinedVal` binding that must persist. Dependency is the core checker. Study note: another engine-invariant test, specifically caller-state preservation across call analysis.
