# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-teams.c

Source group: `group-005026-d5b56ff3b986`
Grouped report: `Docs/researches/groups/group-005026-d5b56ff3b986_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-teams.c`
Purpose: minimal AST regression for `#pragma omp target` containing `#pragma omp teams` over a null statement.

Important symbols/config:
- Single fixture `test`.
- `RUN` uses `%clang_cc1 -fopenmp -ast-dump`.
- Checks concentrate on `OMPTargetDirective`, `OMPTeamsDirective`, nested `CapturedStmt`/`CapturedDecl`, implicit outlined-function params, and `AlwaysInlineAttr`.

Dependencies/integration role:
- Validates the baseline outlining/capture structure for OpenMP teams regions before loop-related clauses complicate the tree.
- Good reference for the layered target-region + teams-region AST scaffolding.

Risks/study notes:
- Small but still structurally brittle because it asserts many implicit nodes.
- Useful as the simplest example of how Clang duplicates capture-related nodes for outlined OpenMP regions.
