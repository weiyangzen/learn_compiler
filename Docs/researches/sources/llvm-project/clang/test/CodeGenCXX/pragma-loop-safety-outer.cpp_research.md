# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-safety-outer.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-safety-outer.cpp`
Checks that an outer `assume_safety` vectorized loop records the inner loop’s memory accesses in its `parallel_accesses` metadata even when the inner loop is merely unrolled. This guards outer-loop alias reasoning.
