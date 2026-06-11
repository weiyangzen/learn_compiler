# Research: sources/llvm-project/clang/test/CodeGen/2002-07-30-UnionTest.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-07-30-UnionTest.c`
Purpose: exercises union layout/access with multiple scalar and aggregate members. Important symbols are recursive `union Q`, `union X`, and assignments to `C`, `A`, `B`, `Z`; risk is type punning storage/layout correctness in emitted IR.
