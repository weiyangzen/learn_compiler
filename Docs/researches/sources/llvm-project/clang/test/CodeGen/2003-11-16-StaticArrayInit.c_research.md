# Research: sources/llvm-project/clang/test/CodeGen/2003-11-16-StaticArrayInit.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-11-16-StaticArrayInit.c`
Purpose: regression for static local pointer initialized from another static local array symbol. Key symbols are `static char x[10]; static char *xend = x + 10;`; risk is local static initializer address arithmetic.
