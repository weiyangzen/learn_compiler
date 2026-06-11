# Research: sources/llvm-project/clang/test/Modules/ModuleModuleDebugInfo.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/ModuleModuleDebugInfo.cpp`
Purpose: verifies standalone debug info for a type (`AF`) reachable through nested module imports from `DebugNestedB.h`. Role: ensures types not directly anchored in the importing TU still get proper DI nodes. Risk: only debug metadata matters.
