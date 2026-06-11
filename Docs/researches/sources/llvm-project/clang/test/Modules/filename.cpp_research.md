# Research: sources/llvm-project/clang/test/Modules/filename.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/filename.cpp`
Purpose: ensures `__FILE__` in a module-owned header reflects the include path used to find it. Role: source-location fidelity regression. Risk: depends on preventing relative resolution from includer directory.
