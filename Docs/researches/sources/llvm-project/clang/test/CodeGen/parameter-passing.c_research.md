# Research: sources/llvm-project/clang/test/CodeGen/parameter-passing.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/parameter-passing.c`
Purpose: end-to-end test that scalars, `_Bool`, complex values, aggregates, and empty structs pass through calls/returns correctly enough for optimization to constant-fold the final check.  
Important symbols/configuration: `BoolTy`, `ScalarTy`, `ComplexTy`, `AggrTy`, `EmptyTy`, the `*_id` and `*_mul` helpers, global `result`, and `f0()`.  
Dependencies/integration: frontend ABI lowering for argument/return classes plus optimizer propagation across the whole chain.  
Risks/study notes: since `g0` must disappear, this is both ABI and optimization-sensitive; empty-struct handling is a notable corner case.
