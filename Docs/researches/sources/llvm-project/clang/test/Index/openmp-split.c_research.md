# Research: sources/llvm-project/clang/test/Index/openmp-split.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/openmp-split.c`
Purpose: validate indexing support for the OpenMP 6.0 `#pragma omp split` directive. The body is minimal so the test isolates directive cursor emission.

Important symbols/configuration: `#pragma omp split counts(3, omp_fill)`, `-fopenmp=libomp`, and `-fopenmp-version=60`. Dependencies are OpenMP parsing in Clang plus `c-index-test`; integration target is the `OMPSplitDirective` cursor and attached integer literal / `ForStmt`. Risk is version sensitivity: this only makes sense when Clang recognizes the OpenMP 6.0 directive spelling.

Study notes: only the literal `3` is checked, not `omp_fill`, so the regression target is primarily directive presence and source extent.
