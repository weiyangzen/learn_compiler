# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-simd.c

Source group: `group-005020-b792a24edbee`
Grouped report: `Docs/researches/groups/group-005020-b792a24edbee_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-simd.c`
Purpose: AST regression test for `#pragma omp simd` with and without `collapse`. Important symbols are `OMPSimdDirective`, `OMPCollapseClause`, nested `ForStmt`s, and the single implicit `__context` parameter; unlike parallel constructs, there are no `.global_tid.` or `.bound_tid.` params. Dependencies are OpenMP SIMD parsing and capture of enclosing loop bounds `x/y/z`. Integration role: establishes the non-threaded SIMD AST shape that combined directives build on. Risks/study notes: because the file checks multiple nesting depths and capture points, it is a good map of where Clang materializes captured loop-bound references in SIMD-only regions.
