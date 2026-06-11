# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-cancel.c

Source group: `group-005019-3fcbed376be5`
Grouped report: `Docs/researches/groups/group-005019-3fcbed376be5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-cancel.c`
Purpose: AST shape test for `#pragma omp cancel parallel` inside a `parallel` region. Important nodes are `OMPParallelDirective`, nested `CapturedStmt`/`CapturedDecl`, and `OMPCancelDirective` marked `openmp_standalone_directive`; the check also asserts the generated implicit TID/context parameters. Integration role: ensures Clang lowers cancel into the OpenMP AST with the expected captured-region plumbing. Risks/study notes: intentionally minimal and fragile to captured-parameter naming or standalone-directive classification changes.
