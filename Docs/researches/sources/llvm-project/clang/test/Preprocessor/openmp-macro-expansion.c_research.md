# Research: sources/llvm-project/clang/test/Preprocessor/openmp-macro-expansion.c

Source group: `group-006027-01c34e4e47d1`
Grouped report: `Docs/researches/groups/group-006027-01c34e4e47d1_research.md`

## `sources/llvm-project/clang/test/Preprocessor/openmp-macro-expansion.c`
Purpose: verifies macro expansion inside OpenMP clauses while preserving the pragma introducer `omp` itself. Important symbols are `omp` macro intentionally shadowing the pragma keyword, `map_to_be_expanded`, `sched_to_be_expanded`, `reda_to_be_expanded`, `redb_to_be_expanded`, and helper macros `N/M/E`. Integration role: checks clause-body macro expansion under `-fopenmp -E` without expanding pragma namespace tokens incorrectly. Study note: the weird `E N>` case ensures tokenization around `>` in schedule arguments is preserved.
