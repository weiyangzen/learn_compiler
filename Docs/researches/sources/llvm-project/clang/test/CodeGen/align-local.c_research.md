# Research: sources/llvm-project/clang/test/CodeGen/align-local.c

Source group: `group-005738-50db1d154e67`
Grouped report: `Docs/researches/groups/group-005738-50db1d154e67_research.md`

## `sources/llvm-project/clang/test/CodeGen/align-local.c`
Purpose: verifies stack allocations honor type and variable alignment attributes. Important symbols/config: aligned typedef `ff` and local anonymous struct `b __attribute((aligned(16)))`; integration is local alloca alignment in LLVM IR. Risks/study notes: both typedef-carried and declaration-carried alignment must survive lowering.
