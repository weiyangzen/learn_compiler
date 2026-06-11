# Research: sources/llvm-project/clang/test/DebugInfo/CXX/ms-bitfields.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/ms-bitfields.cpp`
Checks CodeView/DWARF-style member metadata for packed MS bitfields, specifically offset/size/`DIFlagBitField`/`extraData` for `S::x`. It targets layout-sensitive debug emission under `#pragma pack(1)`, where bitfield offset math is a common ABI regression point.
