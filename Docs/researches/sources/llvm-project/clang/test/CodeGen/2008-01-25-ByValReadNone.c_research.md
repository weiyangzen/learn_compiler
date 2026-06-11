# Research: sources/llvm-project/clang/test/CodeGen/2008-01-25-ByValReadNone.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-01-25-ByValReadNone.c`
Purpose: attribute-correctness regression ensuring functions with byval struct params are not marked `readonly`/`readnone`. Important symbols are `struct S`, `f(struct S x) __attribute__((const))` mutating `x.A[1]`, `g`, `h`; integration is function-attribute inference.
