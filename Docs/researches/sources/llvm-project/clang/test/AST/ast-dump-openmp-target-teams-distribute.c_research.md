# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams-distribute.c

Source group: `group-005023-46f98b4846d5`
Grouped report: `Docs/researches/groups/group-005023-46f98b4846d5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams-distribute.c`
- Purpose: AST regression for `#pragma omp target teams distribute`, using the same five loop-shape scenarios as the simd variant.
- Important symbols/configuration: same `%clang_cc1` + `FileCheck` harness; primary node is `OMPTargetTeamsDistributeDirective` with optional `OMPCollapseClause`, implicit `OMPFirstprivateClause`, multiple `CapturedStmt` layers, `CapturedRecordAttr`, `OMPCaptureKindAttr`, `AlwaysInlineAttr`, and team/task-style implicit params.
- Dependencies/integration role: exercises the non-SIMD path for combined target/teams/distribute outlining and confirms how loop bounds and enclosing state enter the capture records.
- Risks/study notes: highly coupled to current dump layout; compared with the simd file, this test shows a different capture shape in some `DeclRefExpr`/`FieldDecl` locations, which is a useful clue that `distribute` and `distribute simd` do not share identical AST capture plumbing.
