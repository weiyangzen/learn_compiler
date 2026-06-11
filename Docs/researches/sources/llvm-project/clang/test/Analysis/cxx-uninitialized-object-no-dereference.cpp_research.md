# Research: sources/llvm-project/clang/test/Analysis/cxx-uninitialized-object-no-dereference.cpp

Source group: `group-005039-206141115555`
Grouped report: `Docs/researches/groups/group-005039-206141115555_research.md`

## `sources/llvm-project/clang/test/Analysis/cxx-uninitialized-object-no-dereference.cpp`
Focused uninitialized-object regression distinguishing an uninitialized pointer member from an initialized pointer whose pointee may itself be uninitialized. Only `UninitPointerTest` should warn in pedantic mode.
