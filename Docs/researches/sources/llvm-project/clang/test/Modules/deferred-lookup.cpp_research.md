# Research: sources/llvm-project/clang/test/Modules/deferred-lookup.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/deferred-lookup.cpp`
Purpose: tests that deferred lookup in imported headers resolves to an already-declared `N::f(int)`. Dependency: `b.h` from `Inputs/deferred-lookup`. Role: template/deferred lookup after module import regression. Risk: compile-only.
