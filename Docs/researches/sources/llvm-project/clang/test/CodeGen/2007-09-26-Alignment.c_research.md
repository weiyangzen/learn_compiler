# Research: sources/llvm-project/clang/test/CodeGen/2007-09-26-Alignment.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-09-26-Alignment.c`
Purpose: checks local `aligned(16)` variable uses 16-byte stack alignment. Key symbols are local `int x __attribute__((aligned (16))); p(&x);`.
