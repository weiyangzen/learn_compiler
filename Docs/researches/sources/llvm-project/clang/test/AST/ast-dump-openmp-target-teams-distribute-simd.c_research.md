# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams-distribute-simd.c

Source group: `group-005023-46f98b4846d5`
Grouped report: `Docs/researches/groups/group-005023-46f98b4846d5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams-distribute-simd.c`
- Purpose: AST regression for `#pragma omp target teams distribute simd`, covering single-loop, nested-loop, and `collapse(1|2)` forms via `test_one` through `test_five`.
- Important symbols/configuration: `%clang_cc1 -triple x86_64-unknown-unknown -fopenmp -ast-dump` is checked with `FileCheck --match-full-lines -implicit-check-not=openmp_structured_block`; key nodes are `OMPTargetTeamsDistributeSimdDirective`, `OMPCollapseClause`, implicit `OMPFirstprivateClause`, repeated `CapturedStmt`/`CapturedDecl`, `CapturedRecordAttr`, `OMPCaptureKindAttr`, `AlwaysInlineAttr`, and implicit params such as `.global_tid`, `.bound_tid`, `.part_id`, `.privates`, `.copy_fn`, `.task_t`, `dyn_ptr`, and `__context`.
- Dependencies/integration role: depends on Clang AST dump spelling and OpenMP capture/outlining behavior for the combined target+teams+distribute+simd directive; it verifies that enclosing loop-bound parameters are captured into the outlined regions.
- Risks/study notes: very brittle to AST formatting, implicit parameter naming, or capture-layer refactors; the reused loop variable name `i` intentionally stresses nested-scope handling, and `test_five` is useful for seeing `collapse(2)` on a 3-loop nest without flattening the third loop out of the dump.
