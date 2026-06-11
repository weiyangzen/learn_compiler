# Research: sources/llvm-project/clang/test/CodeGenCXX/warn-padded-bitfields.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/warn-padded-bitfields.cpp`
Purpose: focused warning coverage for `-Wpadded-bitfield` on anonymous zero-width fields, oversized bit-fields, and packed exceptions. Important symbols are `S1`-`S7` and their `expected-warning` comments. Dependencies are record-layout diagnostics, especially bit-field alignment rules. Study note: unlike the broader packed test, this one isolates bit-field padding behavior and the packed suppression boundary.
