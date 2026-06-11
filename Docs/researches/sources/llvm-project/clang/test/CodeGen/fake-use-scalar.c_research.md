# Research: sources/llvm-project/clang/test/CodeGen/fake-use-scalar.c

Source group: `group-005766-8fbf96395fc4`
Grouped report: `Docs/researches/groups/group-005766-8fbf96395fc4_research.md`

## `sources/llvm-project/clang/test/CodeGen/fake-use-scalar.c`
Purpose: verifies fake uses are limited to scalar or small-scalarizable variables, excluding volatile and large aggregates. `foo` declares `BigAggr`, `SmallAggr`, arrays, locals, and params; study note is LLVM IR type shape governs fake-use eligibility.
