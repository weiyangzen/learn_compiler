# Research: sources/llvm-project/clang/test/SemaOpenMP/atomic-capture-const-no-crash.c

Source group: `group-006091-703b86465d1d`
Grouped report: `Docs/researches/groups/group-006091-703b86465d1d_research.md`

## `sources/llvm-project/clang/test/SemaOpenMP/atomic-capture-const-no-crash.c`
Purpose: regression test for a past crash in `omp atomic capture` with const assignment. Important symbols: `const int x`, capture block assigning to `x`. Dependencies: `-fopenmp-simd -verify`. Integration role: ensures Clang emits the normal const-assignment error instead of crashing in OpenMP atomic handling. Risks: tiny test, but high value as crash guard. Study notes: issue references in comments document provenance.
