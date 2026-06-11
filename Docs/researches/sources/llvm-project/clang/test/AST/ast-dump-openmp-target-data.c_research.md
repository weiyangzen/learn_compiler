# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-data.c

Source group: `group-005020-b792a24edbee`
Grouped report: `Docs/researches/groups/group-005020-b792a24edbee_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-data.c`
Purpose: AST test for `#pragma omp target data map(x)`. Important nodes are `OMPTargetDataDirective`, `OMPMapClause`, the mapped `DeclRefExpr` to parameter `x`, and the captured null body with implicit `__context`. Dependencies are target-offload directive parsing plus map-clause AST emission. Integration role: baseline for target data environment directives before standalone enter/exit variants or nested target-parallel forms. Risk: exact clause spelling and source ranges are baked into the check.
