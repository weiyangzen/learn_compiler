# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-safety-imperfectly_nested.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-loop-safety-imperfectly_nested.cpp`
Ensures `assume_safety` access groups propagate to outer-loop accesses even when the inner vectorized loop is imperfectly nested. Study this if changing alias/access-group propagation through nested loop bodies.
