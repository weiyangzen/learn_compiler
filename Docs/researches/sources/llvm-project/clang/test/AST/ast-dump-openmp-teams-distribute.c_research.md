# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-teams-distribute.c

Source group: `group-005026-d5b56ff3b986`
Grouped report: `Docs/researches/groups/group-005026-d5b56ff3b986_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-teams-distribute.c`
Purpose: same coverage shape as the SIMD file, but for plain `#pragma omp teams distribute` without SIMD.

Important symbols/config:
- Fixtures `test_one`..`test_five`.
- `RUN` uses `%clang_cc1 -fopenmp -ast-dump` with full-line `FileCheck`.
- Key AST nodes are `OMPTargetDirective`, `OMPTeamsDistributeDirective`, `OMPFirstprivateClause`, `OMPCollapseClause`, `CapturedStmt`/`CapturedDecl`, and `OMPCapturedExprDecl`.

Dependencies/integration role:
- Exercises OpenMP target + teams-distribute lowering and AST dumping, especially capture records and collapsed-loop bookkeeping.
- Serves as the non-SIMD baseline to compare against the `teams distribute simd` variant.

Risks/study notes:
- Also brittle for the same reasons: implicit nodes, exact source columns, and AST printer details.
- `collapse(2)` again checks synthesized linearized trip-count expressions and type widening to `long`.
- The nested `for` loops intentionally reuse `i` to stress scope/capture handling rather than runtime behavior.
