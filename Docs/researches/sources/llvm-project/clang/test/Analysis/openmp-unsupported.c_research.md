# Research: sources/llvm-project/clang/test/Analysis/openmp-unsupported.c

Source group: `group-005043-00b9b1edf079`
Grouped report: `Docs/researches/groups/group-005043-00b9b1edf079_research.md`

## `sources/llvm-project/clang/test/Analysis/openmp-unsupported.c`
Purpose: no-crash coverage when analyzing code compiled with `-fopenmp`. Important symbols are `#pragma omp parallel` and `parallel for`; integration role is basic tolerance of unsupported OpenMP constructs by the builtin checker.
