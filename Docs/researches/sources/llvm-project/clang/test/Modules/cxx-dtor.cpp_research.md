# Research: sources/llvm-project/clang/test/Modules/cxx-dtor.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx-dtor.cpp`
Purpose: emit LLVM for imported destructor-heavy C++ module inputs on Itanium and Windows targets. Dependency: `b.h` from `Inputs/cxx-dtor`. Role: codegen stability regression for destructors across ABIs. Risk: target-sensitive, no local assertions.
