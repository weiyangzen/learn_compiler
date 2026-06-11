# Research: sources/llvm-project/clang/test/CodeGenCXX/ptr-to-member-function.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/ptr-to-member-function.cpp`
Tests overload-resolution ranking and call lowering for member-function pointers on LP64 vs LP32 Darwin. Important pieces are `X::operator pmfa/pmfb`, `g(pmfc)`, and `B1::pmf`; risk is standard conversion ranking or target-dependent member-pointer representation errors.
