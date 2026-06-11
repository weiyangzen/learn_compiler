# Research: sources/llvm-project/clang/test/Index/openmp-tile.c

Source group: `group-005831-0993c43c1d7e`
Grouped report: `Docs/researches/groups/group-005831-0993c43c1d7e_research.md`

## `sources/llvm-project/clang/test/Index/openmp-tile.c`
Purpose: confirm that libclang indexes `#pragma omp tile` and its `sizes(5)` clause. The loop is intentionally trivial.

Important symbols/configuration: `#pragma omp tile sizes(5)` and `c-index-test -test-load-source`. Dependencies are Clang OpenMP parsing and `FileCheck`; integration is the `OMPTileDirective` cursor shape. Risk is limited to directive spelling or AST extent changes.

Study notes: unlike the split/stripe tests, this one does not pass `-fopenmp-version=60`, suggesting `tile` is expected in the default enabled OpenMP support path used here.
