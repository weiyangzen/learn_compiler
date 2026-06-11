# Research: sources/llvm-project/clang/test/CodeGen/block-byref-aggr.c

Source group: `group-005754-a6cbbe5a48c7`
Grouped report: `Docs/researches/groups/group-005754-a6cbbe5a48c7_research.md`

## `sources/llvm-project/clang/test/CodeGen/block-byref-aggr.c`
Purpose: tests sequencing and byref forwarding correctness when assigning aggregates into `__block` variables. `Agg`, `makeAgg`, `test0`, and `test1` are checked instruction-by-instruction to ensure RHS evaluation happens before looking up the byref forwarding address, and that chained assignments copy the realized temporary into both `b` and `a`. Integration role: covers a subtle interaction between block copy semantics and aggregate assignment lowering. Risk/study note: if forwarding is computed too early, a block copy triggered by the RHS could make the destination stale.
