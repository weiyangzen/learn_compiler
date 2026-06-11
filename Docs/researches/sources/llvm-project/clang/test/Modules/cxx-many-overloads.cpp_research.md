# Research: sources/llvm-project/clang/test/Modules/cxx-many-overloads.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/cxx-many-overloads.cpp`
Purpose: smoke test that importing a module with many overloads still resolves `f(N::X<0>())` correctly. Role: overload-set deserialization regression. Risk: compile-only.
