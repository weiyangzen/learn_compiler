# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target.c

Source group: `group-005023-46f98b4846d5`
Grouped report: `Docs/researches/groups/group-005023-46f98b4846d5_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target.c`
- Purpose: minimal AST check for `#pragma omp target` with a `NullStmt` body.
- Important symbols/configuration: checked under `%clang_cc1 -fopenmp -ast-dump`; the expected node is `OMPTargetDirective`, with an inner capture carrying `__context` and `dyn_ptr`, and an outer outlined task-like capture carrying `.global_tid`, `.part_id`, `.privates`, `.copy_fn`, `.task_t`, `__context`, plus `AlwaysInlineAttr` and `CapturedRecordAttr`.
- Dependencies/integration role: provides the baseline offload-region AST shape before adding `teams`, `distribute`, or data clauses.
- Risks/study notes: sensitive to capture-layer count and implicit param ordering; reading this beside `target teams` makes the extra teams-specific outlining obvious.
