# Research: sources/llvm-project/clang/test/CodeGen/2002-07-30-SubregSetAssertion.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-07-30-SubregSetAssertion.c`
Purpose: regression for returning a union containing a pointer field. Key symbols are `union X { void *B; }`, local `A.B = (void*)123`, and returning `A`; integration role is aggregate return lowering.
