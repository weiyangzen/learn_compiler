# Research: sources/llvm-project/clang/test/CodeGen/2003-08-23-LocalUnionTest.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-08-23-LocalUnionTest.c`
Purpose: regression for local type shadowing with unions. Key code declares parameter `union foo* F` then inner-scope `union foo { float X; } A;`; risk is local type identity confusion.
