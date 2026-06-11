# Research: sources/llvm-project/clang/test/CodeGen/2007-11-07-ZeroAggregateAlign.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-11-07-ZeroAggregateAlign.c`
Purpose: verifies zero-initializing a stack aggregate uses the right alignment in `llvm.memset`. Key symbol is `struct A` and local `a = {0};`.
