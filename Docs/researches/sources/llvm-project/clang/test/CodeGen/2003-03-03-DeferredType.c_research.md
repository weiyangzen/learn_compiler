# Research: sources/llvm-project/clang/test/CodeGen/2003-03-03-DeferredType.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2003-03-03-DeferredType.c`
Purpose: regression for forward declaration of a struct before completing its definition after an instance declaration. Key symbols are `struct foo A;` then completed `struct foo`; risk is deferred type completion in IR.
