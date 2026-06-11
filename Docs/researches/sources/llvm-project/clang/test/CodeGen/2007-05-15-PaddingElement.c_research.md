# Research: sources/llvm-project/clang/test/CodeGen/2007-05-15-PaddingElement.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-05-15-PaddingElement.c`
Purpose: regression ensuring union copy preserves padded subobject data. Important symbols are `struct A`, `struct B`, `union X`, and `check()` returning comparison on copied byte; risk is padding-element loss during copy.
