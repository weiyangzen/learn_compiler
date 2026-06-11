# Research: sources/llvm-project/clang/test/Modules/missing-framework-header.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/missing-framework-header.cpp`
Purpose/role: verifies missing framework submodule warnings when a module includes a framework header not covered by its umbrella traversal. Important symbols/configuration: framework `FW` has umbrella `FW.h` including `One.h`; unrelated `Two.h` exists and `Mod.h` includes `FW/Two.h`; build expects `warning: missing submodule 'FW.Two'`. Dependencies/integration: combines framework search (`-iframework`) with a normal module `Mod`. Risks/study notes: covers Apple-style framework submodule inference.
