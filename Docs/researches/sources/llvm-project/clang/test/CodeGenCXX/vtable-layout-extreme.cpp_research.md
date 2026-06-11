# Research: sources/llvm-project/clang/test/CodeGenCXX/vtable-layout-extreme.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtable-layout-extreme.cpp`
Purpose: host-target version of the same extreme hierarchy vtable dump test. Important symbols and expected 87-entry `C9` table match the address-space variant. Dependencies are plain Itanium layout dumping. Study note: together with the address-space file, this helps isolate whether failures come from layout logic or address-space-specific lowering.
