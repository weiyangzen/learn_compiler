# Research: sources/llvm-project/clang/test/CodeGen/2002-08-19-RecursiveLocals.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-08-19-RecursiveLocals.c`
Purpose: smoke test for mutually referential static and external globals. Important symbols are `struct list A/B/C/D` with forward declarations; integration is global initializer/reference emission; risk is self-referential constant resolution.
