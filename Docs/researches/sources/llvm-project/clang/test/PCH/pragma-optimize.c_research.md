# Research: sources/llvm-project/clang/test/PCH/pragma-optimize.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/PCH/pragma-optimize.c`
Purpose: checks that `#pragma clang optimize off` stored in a PCH still marks later functions as `optnone`/`noinline`. The second phase defines `f()` and `FileCheck` inspects emitted LLVM attributes. Integration role is pragma-driven codegen attribute propagation across AST-file boundaries.
