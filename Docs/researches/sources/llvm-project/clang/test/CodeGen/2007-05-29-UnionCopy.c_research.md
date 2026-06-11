# Research: sources/llvm-project/clang/test/CodeGen/2007-05-29-UnionCopy.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-05-29-UnionCopy.c`
Purpose: verifies union assignment lowers via `memcpy`. Important symbols are `union U { struct A a; struct B b; };` and `*u = *v;`.
