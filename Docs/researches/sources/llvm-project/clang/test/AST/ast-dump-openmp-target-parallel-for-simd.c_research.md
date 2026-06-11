# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-parallel-for-simd.c

Source group: `group-005020-b792a24edbee`
Grouped report: `Docs/researches/groups/group-005020-b792a24edbee_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-parallel-for-simd.c`
Purpose: exhaustive AST regression test for the combined offload directive `#pragma omp target parallel for simd`. Important symbols are `OMPTargetParallelForSimdDirective`, optional `OMPCollapseClause`, implicit `OMPFirstprivateClause` for captured loop-bound params, and multiple nested `CapturedStmt`/`CapturedDecl` layers that expose host task, target region, parallel region, and loop/SIMD captures. Dependencies are deep: OpenMP target offload parsing, capture record synthesis (`RecordDecl`, `FieldDecl`, `OMPCaptureKindAttr`), and standard loop AST dumping. Integration role: this is the most complete visible example of Clang’s target+parallel+SIMD capture ABI in AST form. Risks/study notes: it is extremely brittle and verbose, but very useful for tracing where each enclosing variable becomes firstprivate and how offload regions synthesize both task-style and worker-style wrappers.
