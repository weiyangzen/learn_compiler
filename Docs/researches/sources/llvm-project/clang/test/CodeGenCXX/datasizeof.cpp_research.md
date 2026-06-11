# Research: sources/llvm-project/clang/test/CodeGenCXX/datasizeof.cpp

Source group: `group-005784-ff3c0defd29d`
Grouped report: `Docs/researches/groups/group-005784-ff3c0defd29d_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/datasizeof.cpp`
Purpose: regression for `__datasizeof` side effects and size computation. Important symbol is `test(int)` using `__datasizeof(int[i++])`; checks ensure `i++` still occurs and size multiplication uses the pre-increment value. Study note: this is a tiny front-end semantic correctness test.
