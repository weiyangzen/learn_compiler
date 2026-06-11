# Research: sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_grainsize_messages.cpp

Source group: `group-005898-8b8437db78ed`
Grouped report: `Docs/researches/groups/group-005898-8b8437db78ed_research.md`

## `sources/llvm-project/clang/test/OpenMP/parallel_masked_taskloop_simd_grainsize_messages.cpp`
- Purpose: diagnostics test for `grainsize(...)`.
- Important symbols: `tmain<T,S>`, `foobool`, `S1`, and paired `main` coverage.
- Configuration: tested for default and OpenMP 5.1 semantics, under both `-fopenmp` and `-fopenmp-simd`.
- Dependencies/integration: validates clause parsing, expression/type acceptance, strictly positive integer requirement, duplicate-clause rejection, and mutual exclusivity with `num_tasks`.
- Risks: mutual-exclusion diagnostics can move if clause validation ordering changes.
- Study notes: this file is the direct complement to the `num_tasks` file; together they encode that only one of the scheduling-count clauses may appear.
