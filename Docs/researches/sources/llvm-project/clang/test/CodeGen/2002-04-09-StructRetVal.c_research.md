# Research: sources/llvm-project/clang/test/CodeGen/2002-04-09-StructRetVal.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-04-09-StructRetVal.c`
Purpose: checks ignoring a struct-returning call still lowers correctly. Key symbols are `struct S` and `func_returning_struct();` in `loop`; integration role is ABI handling of discarded aggregate return values.
