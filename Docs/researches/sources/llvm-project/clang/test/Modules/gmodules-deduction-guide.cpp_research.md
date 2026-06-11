# Research: sources/llvm-project/clang/test/Modules/gmodules-deduction-guide.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/gmodules-deduction-guide.cpp`
Purpose: debug-info regression for deduction guides in PCH/object-container output. Dependency: `gmodules-deduction-guide.h`. Role: ensures instantiated `S<A>` appears in DI metadata. Risk: asserts/`-debug-only=pchcontainer` required.
