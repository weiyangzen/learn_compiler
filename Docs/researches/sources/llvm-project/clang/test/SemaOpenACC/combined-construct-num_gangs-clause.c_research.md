# Research: sources/llvm-project/clang/test/SemaOpenACC/combined-construct-num_gangs-clause.c

Source group: `group-006087-918c5576f2c6`
Grouped report: `Docs/researches/groups/group-006087-918c5576f2c6_research.md`

## `sources/llvm-project/clang/test/SemaOpenACC/combined-construct-num_gangs-clause.c`
Purpose: C semantic validation for `num_gangs` legality, duplication, typing, and arity on combined loops. Important symbols/config: `getS`, `getF`, duplicate-clause diagnostics both globally and inside `device_type` regions, and maximum-argument checks differing between `kernels` and `parallel`. Dependencies/integration: exercises cross-clause state tracking and integer-type enforcement for compute-loop tuning clauses. Risks/study notes: the `device_type` region tests are important because they verify scoped duplicate rules rather than simple whole-directive duplication.
