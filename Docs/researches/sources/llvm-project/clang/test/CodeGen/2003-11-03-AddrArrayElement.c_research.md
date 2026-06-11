# Research: sources/llvm-project/clang/test/CodeGen/2003-11-03-AddrArrayElement.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-03-AddrArrayElement.c`
Purpose: checks address-of-array-element lowers to GEP rather than casts/arithmetic. Important symbol is global `char Global[100];` and `return &Global[i];`; integration is typed pointer arithmetic emission.
