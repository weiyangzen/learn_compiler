# Research: sources/llvm-project/clang/test/CodeGen/builtins-array-rank.cpp

Source group: `group-005755-5755130cbe7c`
Grouped report: `Docs/researches/groups/group-005755-5755130cbe7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/builtins-array-rank.cpp`
Tiny compile-time test for `__array_rank`. It verifies the builtin constant-folds in ordinary expressions (`__array_rank(int[10]) | 2` -> `3`), so its role is builtin type-trait codegen stability.
