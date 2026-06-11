# Research: sources/llvm-project/clang/test/SemaCXX/ms_struct-bitfield-padding.cpp

Source group: `group-006074-511779539651`
Grouped report: `Docs/researches/groups/group-006074-511779539651_research.md`

## `sources/llvm-project/clang/test/SemaCXX/ms_struct-bitfield-padding.cpp`
- `Purpose / integration`: Warning and layout test for `-Wms-bitfield-padding` and Microsoft ABI bit-field packing differences, especially with enums of differing storage sizes.
- `Key points`: Structs `G`, `I`, `N`, `O`, `P`, `Q`, `R`, `S` trigger warnings when adjacent bit-fields have different storage unit sizes; `MS_BITFIELDS` toggles expected overall sizes. This is important ABI-diagnostic coverage, not just syntax.
