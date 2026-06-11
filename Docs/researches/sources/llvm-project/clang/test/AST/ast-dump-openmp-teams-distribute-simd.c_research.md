# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-teams-distribute-simd.c

Source group: `group-005026-d5b56ff3b986`
Grouped report: `Docs/researches/groups/group-005026-d5b56ff3b986_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-teams-distribute-simd.c`
Purpose: exhaustive AST-dump regression for `#pragma omp target` + `#pragma omp teams distribute simd`, covering single-loop, nested-loop, and `collapse(1|2)` cases.

Important symbols/config:
- `test_one`..`test_five` are fixtures only.
- `RUN` uses `%clang_cc1 -fopenmp -ast-dump` and `FileCheck --match-full-lines -implicit-check-not=openmp_structured_block`.
- Checks focus on `OMPTargetDirective`, `OMPTeamsDistributeSimdDirective`, `OMPFirstprivateClause`, `OMPCollapseClause`, `CapturedStmt`/`CapturedDecl`, `OMPCapturedExprDecl`, and implicit runtime params such as `.global_tid.`, `.bound_tid.`, `dyn_ptr`, `.part_id.`, `.privates.`.

Dependencies/integration role:
- Depends on Clang OpenMP parsing/semantic lowering, AST outlining for target/teams regions, and AST dumper spelling.
- Acts as a high-detail contract for how OpenMP SIMD teams-distribute regions are represented after capture/outlining.

Risks/study notes:
- Very brittle: full-line matching and repeated implicit nodes make it sensitive to AST formatting, capture naming, and source-location drift.
- `collapse(2)` introduces linearized iteration-space expressions, including widened `long` arithmetic in some captured expressions.
- `test_five` is useful for studying partial collapse: only the first two loops are collapsed, while the third remains nested.
