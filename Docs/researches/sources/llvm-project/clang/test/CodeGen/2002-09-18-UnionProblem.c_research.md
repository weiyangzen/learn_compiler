# Research: sources/llvm-project/clang/test/CodeGen/2002-09-18-UnionProblem.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-09-18-UnionProblem.c`
Purpose: checks union of struct and scalar used to synthesize a `short`. Key symbols are `DWunion rr`, writes to `rr.s.high`, returns `rr.ll`; risk is union field aliasing/layout.
