# Research: sources/llvm-project/clang/test/CodeGen/2002-07-31-SubregFailure.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-07-31-SubregFailure.c`
Purpose: regression around union containing pointer-to-array and arithmetic on it. Key symbols are `ptrs abase; abase.ap+=27; Assignment(*abase.ap);`; risk is pointer-to-array scaling and union access lowering.
