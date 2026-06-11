# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-deviceptr-clause.cpp

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-deviceptr-clause.cpp`
Purpose: C++ `deviceptr` coverage, adding templates and a conversion-bearing struct `S` whose conversion operator is intentionally irrelevant because the clause requires pointer variables, not convertible expressions. `Templ` and `inst` assert failures for scalars, arrays, structs, and NTTP refs, while accepting pointer lvalues and pointer members. Integration role: protects the semantic rule that no user-defined conversion should rescue invalid `deviceptr` operands. Risk: easy place for accidental expression-conversion leakage.
