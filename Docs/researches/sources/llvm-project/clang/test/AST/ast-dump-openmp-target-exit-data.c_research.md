# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-exit-data.c

Source group: `group-005020-b792a24edbee`
Grouped report: `Docs/researches/groups/group-005020-b792a24edbee_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-exit-data.c`
Purpose: mirror of the enter-data test for `#pragma omp target exit data map(from: x)`. The important AST surface is the same special standalone form: `OMPTargetExitDataDirective`, `OMPMapClause`, `openmp_standalone_directive`, `AlwaysInlineAttr`, and the task-style implicit parameters. Dependencies and integration role match the enter-data file, but for host copy-back semantics instead of copy-in. Risks/study notes: keeping enter/exit tests parallel helps catch accidental asymmetry in AST lowering.
