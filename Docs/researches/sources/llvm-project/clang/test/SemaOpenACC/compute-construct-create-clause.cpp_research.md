# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-create-clause.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-create-clause.cpp`
Purpose: C++ version of compute `create`, focused on templates, NTTPs, and dependent varlists. Key symbols are `TemplUses`, `NTTP`, and `Inst`; the file shows valid dependent array/pointer forms and invalid unary/non-reference NTTP cases. Integration role: ensures `create` behaves consistently with other C++ data-motion clauses during instantiation. Risk/study: compare with `copy/copyin/copyout/no_create/present` to see shared varlist semantics factored across clauses.
