# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-parallel-for.c

Source group: `group-005020-b792a24edbee`
Grouped report: `Docs/researches/groups/group-005020-b792a24edbee_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-parallel-for.c`
Purpose: same exhaustive pattern as the previous file, but for `#pragma omp target parallel for` without SIMD. Core nodes are `OMPTargetParallelForDirective`, optional `OMPCollapseClause`, implicit `OMPFirstprivateClause`, repeated `CapturedStmt` nesting, synthesized capture records, and loop-bound `DeclRefExpr`s. Integration role: baseline offloaded worksharing-parallel form, useful to compare against the SIMD variant to isolate what SIMD adds and what target-parallel-for already requires. Risks/study notes: the sheer amount of exact text means harmless internal refactors can break it; the differing capture source columns across `test_one`..`test_five` are a clue to how capture origin is tracked.
