# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-taskgroup.c

Source group: `group-005023-46f98b4846d5`
Grouped report: `Docs/researches/groups/group-005023-46f98b4846d5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-taskgroup.c`
- Purpose: minimal AST regression for the structured synchronization directive `#pragma omp taskgroup`.
- Important symbols/configuration: same AST-dump/FileCheck harness; the expected node is `OMPTaskgroupDirective` with a single `CapturedStmt` and a `CapturedDecl` containing only a `NullStmt` and implicit `__context`.
- Dependencies/integration role: serves as the lightweight baseline for region-style task synchronization that is not lowered like a full task body.
- Risks/study notes: especially sensitive to whether Clang models `taskgroup` as a captured structured region or as a standalone directive; unlike `task` and `taskloop`, there is no `AlwaysInlineAttr` or task runtime parameter pack in the checked dump.
