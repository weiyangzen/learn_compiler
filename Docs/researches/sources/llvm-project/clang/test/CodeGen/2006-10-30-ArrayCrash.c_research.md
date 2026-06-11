# Research: sources/llvm-project/clang/test/CodeGen/2006-10-30-ArrayCrash.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2006-10-30-ArrayCrash.c`
Purpose: crash regression for accessing a bitfield in a struct with preceding array member under `-O3`. Key symbols are `struct S { short f1[3]; unsigned int f2 : 1; }; if (A->f2) foo();`.
