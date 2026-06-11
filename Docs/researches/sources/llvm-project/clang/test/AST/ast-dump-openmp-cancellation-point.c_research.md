# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-cancellation-point.c

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-cancellation-point.c`
Purpose: same structural coverage as the cancel test, but for `#pragma omp cancellation point parallel`. Key symbols are `OMPCancellationPointDirective` plus the same enclosing `OMPParallelDirective` capture machinery. Integration role: distinguishes cancellation-point AST emission from full cancel while reusing the same OpenMP region lowering path. Risks/study notes: mainly guards directive kind spelling and capture layout.
