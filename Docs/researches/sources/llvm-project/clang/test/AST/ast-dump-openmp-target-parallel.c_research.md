# Research: sources/llvm-project/clang/test/AST/ast-dump-openmp-target-parallel.c

Source group: `group-005020-b792a24edbee`
Grouped report: `Docs/researches/groups/group-005020-b792a24edbee_research.md`

## `sources/llvm-project/clang/test/AST/ast-dump-openmp-target-parallel.c`
Purpose: minimal AST test for `#pragma omp target parallel`. Even this simplest target-parallel form expands into several nested `CapturedStmt`/`CapturedDecl` layers, including worker-style `.global_tid.`/`.bound_tid.` params and outer task-style `.global_tid.`, `.part_id.`, `.privates.`, `.copy_fn.`, `.task_t.`, plus `AlwaysInlineAttr`. Dependencies are target offload lowering and capture-record synthesis, not just parser recognition. Integration role: baseline reference for the offloaded parallel-region capture stack that the `target parallel for*` files elaborate. Risks/study notes: this file is dense for such a small input, so it is a good study case for Clang’s offload capture ABI but also one of the most formatting-fragile tests in the set.
