# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams.c

Source group: `group-005023-46f98b4846d5`
Grouped report: `Docs/researches/groups/group-005023-46f98b4846d5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-teams.c`
- Purpose: minimal AST check for `#pragma omp target teams` with an empty structured body.
- Important symbols/configuration: the harness is the same `-fopenmp -ast-dump` + full-line `FileCheck`; the key node is `OMPTargetTeamsDirective`, and the dump expects three capture layers with `CapturedStmt`, `CapturedDecl`, `CapturedRecordAttr`, `AlwaysInlineAttr`, and implicit params including `.global_tid`, `.bound_tid`, `.part_id`, `.privates`, `.copy_fn`, `.task_t`, `dyn_ptr`, and `__context`.
- Dependencies/integration role: acts as a baseline for how Clang models a target-teams region even when the body is only a `NullStmt`, exposing the extra outlined regions introduced by `teams`.
- Risks/study notes: fragile to any change in outlining depth or implicit ABI names; comparing this file with plain `target` is the quickest way to isolate what `teams` adds to the AST.
