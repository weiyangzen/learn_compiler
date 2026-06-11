# Research: sources/llvm-project/clang/test/CodeGen/2004-01-01-UnknownInitSize.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2004-01-01-UnknownInitSize.c`
Purpose: regression for flexible-array-member initializer where total size is source-level unusual. Important symbols are `struct one { int a; int values[]; }; struct one hobbit = {5, {1, 2, 3}};`; risk is sizing during constant emission.
