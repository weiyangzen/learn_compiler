# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-enter-data.c

Source group: `group-005020-b792a24edbee`
Grouped report: `Docs/researches/groups/group-005020-b792a24edbee_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-enter-data.c`
Purpose: AST coverage for standalone `#pragma omp target enter data map(to: x)`. Key details are `OMPTargetEnterDataDirective`, the `openmp_standalone_directive` marker, the `OMPMapClause`, and the special captured task-like wrapper with `AlwaysInlineAttr` plus implicit params `.global_tid.`, `.part_id.`, `.privates.`, `.copy_fn.`, `.task_t.`, and `__context`. Integration role: documents that standalone target data movement uses a different capture ABI shape than block directives. Risks/study notes: the backslash-continued pragma and many implicit params make this especially brittle, but it is valuable for understanding OpenMP runtime-lowering hooks exposed in the AST.
