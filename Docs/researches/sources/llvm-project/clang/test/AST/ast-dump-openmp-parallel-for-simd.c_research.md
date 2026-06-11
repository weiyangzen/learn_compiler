# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-parallel-for-simd.c

Source group: `group-005020-b792a24edbee`
Grouped report: `Docs/researches/groups/group-005020-b792a24edbee_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-parallel-for-simd.c`
Purpose: AST regression test for `#pragma omp parallel for simd`, especially loop-body capture shape and `collapse(N)` clause dumping. It runs `clang_cc1` with `-fopenmp` and uses `FileCheck --match-full-lines -implicit-check-not=openmp_structured_block`, so the dump must match exactly and must not expose the old internal `openmp_structured_block` marker. Important symbols are the five `test_*` functions, `OMPParallelForSimdDirective`, `OMPCollapseClause`, nested `ForStmt`s, and the implicit capture parameters `.global_tid.`, `.bound_tid.`, and `__context`. Dependencies are Clang AST dump formatting and OpenMP parsing/lowering for captured loop bounds from enclosing params `x/y/z`. Integration role: guards the AST contract for combined parallel+worksharing+SIMD directives across 1-, 2-, and 3-level loop nests. Risks/study notes: this is highly brittle to AST printer spelling, source-location formatting, or capture-model changes; it is also useful for seeing that loop bounds become captured `DeclRefExpr`s marked `refers_to_enclosing_variable_or_capture`.
