# Research: sources/llvm-project/clang/test/CodeGenCXX/pr45964-decomp-transform.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pr45964-decomp-transform.cpp`
Structured-binding regression for `auto [b] = a;` where `a` is a global array. CodeGen must materialize a local array copy and loop over elements; study this when changing decomposition declaration lowering for arrays.
