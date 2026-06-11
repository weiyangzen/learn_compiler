# Research: sources/llvm-project/clang/test/Analysis/taint-dumps.c

Source group: `group-005048-01612712b5eb`
Grouped report: `Docs/researches/groups/group-005048-01612712b5eb_research.md`

## `sources/llvm-project/clang/test/Analysis/taint-dumps.c`
Purpose: verifies `clang_analyzer_printState()` includes tainted symbol dumps. `getchar()` taints `x`, and FileCheck expects a `Tainted symbols:` section with the conjured symbol. Integration role: tests debug-state serialization for taint, useful for checker debugging rather than end-user diagnostics. Dependency surface is minimal: `optin.taint` plus `debug.ExprInspection`.
