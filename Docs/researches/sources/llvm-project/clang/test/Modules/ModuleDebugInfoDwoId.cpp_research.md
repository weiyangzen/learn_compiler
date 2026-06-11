# Research: sources/llvm-project/clang/test/Modules/ModuleDebugInfoDwoId.cpp

Source group: `group-005838-576aa98aeaf5`
Grouped report: `Docs/researches/groups/group-005838-576aa98aeaf5_research.md`

## `sources/llvm-project/clang/test/Modules/ModuleDebugInfoDwoId.cpp`
Purpose: checks module DWO IDs match the main file’s DWO ID under `-dwarf-ext-refs`. Key symbol: imported `DebugDwoId`, object `Dummy d`. Role: debug-info consistency regression across PCM/main TU boundaries. Risk: verifies exact emitted IDs, so it is sensitive to container metadata generation.
