# Research: sources/llvm-project/clang/test/Modules/multiple-include.cpp

Source group: `group-005839-030cd614afc5`
Grouped report: `Docs/researches/groups/group-005839-030cd614afc5_research.md`

## `sources/llvm-project/clang/test/Modules/multiple-include.cpp`
Purpose/role: smoke test that multiple layered includes under local submodule visibility still expose the expected function. Important symbols/configuration: includes `b.h`, then initializes `int c = get();`. Dependencies/integration: `%S/Inputs/multiple-include` via implicit module maps. Risks/study notes: tiny but useful for repeated-include + LSV reachability issues.
