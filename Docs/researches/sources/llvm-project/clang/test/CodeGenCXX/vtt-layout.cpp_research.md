# Research: sources/llvm-project/clang/test/CodeGenCXX/vtt-layout.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtt-layout.cpp`
Purpose: host-target equivalent of the previous VTT/VTC layout test. Important symbols are the same `_ZTT*`, `_ZTV*`, `_ZTC*` constants and the pure/deleted virtual placeholders without address-space casts. Dependencies are Itanium VTT layout and construction-vtable emission. Study note: good paired reading with the address-space version for seeing exactly what target lowering changes and what ABI layout does not.
