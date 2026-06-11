# Research: sources/llvm-project/clang/test/CodeGen/2007-09-27-ComplexIntCompare.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-09-27-ComplexIntCompare.c`
Purpose: regression for comparing returned complex-integer aggregates. Important symbols are `_Complex unsigned short`, global `gs`, `foo()` returning struct `s`, and `abort/exit` use; integration is aggregate return + complex compare semantics.
