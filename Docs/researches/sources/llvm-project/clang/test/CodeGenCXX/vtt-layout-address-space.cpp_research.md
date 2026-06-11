# Research: sources/llvm-project/clang/test/CodeGenCXX/vtt-layout-address-space.cpp

Source group: `group-005797-331e8e652085`
Grouped report: `Docs/researches/groups/group-005797-331e8e652085_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/vtt-layout-address-space.cpp`
Purpose: validate exact VTT and construction-vtable constants in address-space-aware IR, including pure/deleted virtual placeholders. Important symbols are `Test1`-`Test6`, especially `_ZTT*`, `_ZTV*`, `_ZTC*`, and references to `__cxa_pure_virtual` / `__cxa_deleted_virtual` via `addrspacecast`. Dependencies are VTT layout rules from the Itanium ABI and AMDGPU constant/address-space lowering. Risk/study note: this is a precise structural check; small layout or GEP-range changes will break it.
