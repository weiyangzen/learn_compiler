# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-update.c

Source group: `group-005023-46f98b4846d5`
Grouped report: `Docs/researches/groups/group-005023-46f98b4846d5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-update.c`
- Purpose: AST regression for the standalone data-motion directive `#pragma omp target update to(x)`.
- Important symbols/configuration: the run line again uses `%clang_cc1 ... -fopenmp -ast-dump`; the dump checks `OMPTargetUpdateDirective` marked `openmp_standalone_directive`, an `OMPToClause` referencing `x`, and a synthetic `CapturedStmt` containing an empty `CompoundStmt` plus task-style implicit params and `AlwaysInlineAttr`.
- Dependencies/integration role: verifies that a standalone target-update directive still gets modeled with an outlined runtime wrapper even though it has no structured statement body.
- Risks/study notes: brittle to how Clang chooses to represent standalone directives; notable detail is that the only explicit source operand is the `to(x)` reference, with no implicit `firstprivate` clause.
