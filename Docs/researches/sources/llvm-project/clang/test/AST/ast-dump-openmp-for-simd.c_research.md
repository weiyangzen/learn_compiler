# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-for-simd.c

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-for-simd.c`
Purpose: exercises `for simd` AST generation across nested loops and `collapse`. Important nodes are `OMPForSimdDirective`, optional `OMPCollapseClause`, `CapturedStmt`, and the single implicit `__context` parameter. Integration role: baseline for OpenMP worksharing+SIMD without outer `parallel` or `distribute`. Risks/study notes: compare against `for.c` and `distribute-simd.c` to see which AST differences come from worksharing versus distribution.
