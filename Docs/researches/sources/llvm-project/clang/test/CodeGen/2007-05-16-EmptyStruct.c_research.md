# Research: sources/llvm-project/clang/test/CodeGen/2007-05-16-EmptyStruct.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-05-16-EmptyStruct.c`
Purpose: checks pointer-to-empty-struct global is emitted as null pointer. Only symbol is `struct { } *X;`; integration is empty-type global lowering.
