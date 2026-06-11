# Research: sources/llvm-project/clang/test/Modules/declare-use-compatible.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/declare-use-compatible.cpp`
Purpose: checks compatibility when mixing modules built with and without `-fmodules-decluse`/`-fmodules-strict-decluse`. Dependency: `b.h`. Role: confirms decluse enforcement is a use-site rule, not an incompatibility in PCM loading. Risk: compile-only.
