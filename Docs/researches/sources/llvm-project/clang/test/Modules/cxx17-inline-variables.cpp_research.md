# Research: sources/llvm-project/clang/test/Modules/cxx17-inline-variables.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx17-inline-variables.cpp`
Purpose: checks inline variable / constexpr class template member usage across modules in C++17. Key symbol: `ak<bool, true>::value`. Role: regression for inline variable definition visibility after imports. Risk: minimal code, semantics in module build.
