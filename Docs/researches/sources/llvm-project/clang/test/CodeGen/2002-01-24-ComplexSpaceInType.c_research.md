# Research: sources/llvm-project/clang/test/CodeGen/2002-01-24-ComplexSpaceInType.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-01-24-ComplexSpaceInType.c`
Purpose: regression that type names with spaces not break emitted LLVM type names. Visible code uses an anonymous struct array `Array[10]`; integration is compile-only; study note is comment documents a historical `%complex int` naming bug.
