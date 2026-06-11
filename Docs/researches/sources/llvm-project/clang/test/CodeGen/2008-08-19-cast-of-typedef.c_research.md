# Research: sources/llvm-project/clang/test/CodeGen/2008-08-19-cast-of-typedef.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-08-19-cast-of-typedef.c`
Purpose: compile-only regression for casting an array-typed typedef member to `long`. Important symbols are typedef `T[4]`, `struct s`, and `bar((long) x->f0);`; integration is array decay/cast handling.
