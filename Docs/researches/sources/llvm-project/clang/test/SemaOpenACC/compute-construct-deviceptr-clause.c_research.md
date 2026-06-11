# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-deviceptr-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-deviceptr-clause.c`
Purpose: validates pointer-only semantics for compute `deviceptr` in C. `uses` checks scalars, arrays, array elements, sub-arrays, struct objects, and struct members, with only actual pointer variables or pointer members accepted; it also rejects use on `loop`. Integration role: defines the non-varlist special-case rules for pointer attachment on compute constructs. Risk/study: good reference for how OpenACC distinguishes pointer expressions from pointer-typed lvalues.
