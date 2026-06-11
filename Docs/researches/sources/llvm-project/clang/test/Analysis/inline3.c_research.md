# Research: sources/llvm-project/clang/test/Analysis/inline3.c

Source group: `group-005041-5a5a3e3c43a4`
Grouped report: `Docs/researches/groups/group-005041-5a5a3e3c43a4_research.md`

## `sources/llvm-project/clang/test/Analysis/inline3.c`
Purpose: regression for using the correct `AnalysisDeclContext` on callee entry during inlining. Important symbols are global `a`, `f1`, and caller `f2`; the tested expression is block-level `1 && a`. Dependency is the core checker only. Study note: the test is about correct classification of expressions in environment construction, not about control-flow precision.
