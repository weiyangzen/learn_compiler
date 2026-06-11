# Research: sources/llvm-project/clang/test/CodeGen/2011-03-02-UnionInitializer.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2011-03-02-UnionInitializer.c`
Purpose: compile-only regression for initializing a union whose first member is an unnamed bitfield. Key symbol is `u17_017 = {17.17};`; risk is first-meaningful-member selection.
