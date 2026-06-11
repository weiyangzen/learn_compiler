# Research: sources/llvm-project/clang/test/CodeGen/2002-05-23-StaticValues.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-05-23-StaticValues.c`
Purpose: checks internal linkage marking for `static` globals/functions. Key symbols are global `X`, static `Y`, static `foo`, and returning `&Y`; integration is compile-only but tests visibility metadata indirectly.
