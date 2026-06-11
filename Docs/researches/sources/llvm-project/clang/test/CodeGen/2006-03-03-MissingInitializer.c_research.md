# Research: sources/llvm-project/clang/test/CodeGen/2006-03-03-MissingInitializer.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2006-03-03-MissingInitializer.c`
Purpose: regression for local aggregate init referencing a static local. Key symbols are `static int nate = 0; struct X bob = { &nate, 14 };`; integration is local constant initialization plus global emission of the static.
