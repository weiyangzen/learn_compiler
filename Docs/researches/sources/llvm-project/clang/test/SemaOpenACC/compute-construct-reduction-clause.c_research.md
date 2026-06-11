# Research: sources/llvm-project/clang/test/SemaOpenACC/compute-construct-reduction-clause.c

Source group: `group-006088-5d6ec0445e2a`
Grouped report: `Docs/researches/groups/group-006088-5d6ec0445e2a_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/compute-construct-reduction-clause.c`
Purpose: C semantic coverage for `reduction`, including operator/type validity and interaction with `num_gangs`. `uses` tests allowed directives (`parallel`/`serial`), forbidden `kernels`, composite-of-scalars vs nested-composite rejection, array and sub-array legality, invalid member references, and operation-specific failures such as `&` on `float`. Integration role: defines the most type-sensitive varlist clause in this group. Risk: diagnostics depend on synthetic combiner formation, so internal implementation changes can ripple here.
