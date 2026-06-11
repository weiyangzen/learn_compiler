# Research: sources/llvm-project/clang/test/CodeGen/2007-03-27-VarLengthArray.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2007-03-27-VarLengthArray.c`
Purpose: checks VLA element access lowers with typed GEP. Key symbols are local `int x[n]; f(x); return x[m];`; integration is VLA stack layout.
