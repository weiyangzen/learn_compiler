# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-parallel.c

Source group: `group-005020-b792a24edbee`
Grouped report: `Docs/researches/groups/group-005020-b792a24edbee_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-parallel.c`
Purpose: minimal AST smoke test for `#pragma omp parallel`. It validates a single `OMPParallelDirective` wrapping a `CapturedStmt` with a `NullStmt` body and implicit `.global_tid.`, `.bound_tid.`, and `__context` parameters. Dependency surface is small: `clang_cc1 -fopenmp -ast-dump` plus exact `FileCheck` matching. Integration role: baseline reference for how plain parallel regions appear before layering on loops, sections, or target offload. Risk: extremely sensitive to printer or capture-parameter spelling changes.
