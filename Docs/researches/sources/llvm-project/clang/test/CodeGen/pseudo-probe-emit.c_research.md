# Research: sources/llvm-project/clang/test/CodeGen/pseudo-probe-emit.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pseudo-probe-emit.c`
Purpose: checks `-fpseudo-probe-for-profiling` emits `llvm.pseudoprobe` intrinsics at function entry and control-flow points. Important symbols are `foo`, `bar`, `go`; dependency is debug info plus pseudo-probe instrumentation. Integration role: protects profiling/debug correlation instrumentation in IR; risk is CFG/location numbering brittleness.
