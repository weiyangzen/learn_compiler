# Research: sources/llvm-project/clang/test/CodeGen/indirect-goto.c

Source group: `group-005767-51fcee18b3f6`
Grouped report: `Docs/researches/groups/group-005767-51fcee18b3f6_research.md`

## `sources/llvm-project/clang/test/CodeGen/indirect-goto.c`
Purpose: optimizer sanity test for GNU computed goto with local-label address arrays, including one automatic and one static const table. Symbols are `foo`, `foo2`, and `main`; the run line simply greps for `ret i32 2520`, relying on O3 to constant-fold the final result. Dependencies are label-address extensions, indirect goto lowering, and aggressive optimization/constant propagation. Integration role is both feature support and optimizer correctness.
