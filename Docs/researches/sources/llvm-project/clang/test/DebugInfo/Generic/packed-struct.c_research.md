# Research: sources/llvm-project/clang/test/DebugInfo/Generic/packed-struct.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/packed-struct.c`
Purpose: detailed struct-layout regression covering normal, implicitly packed, and `#pragma pack(1|4)` bitfield-containing structs. Important symbols are `size8*`, `layout0..3`, member offsets/alignments, and IR struct layout types. Integration is record layout plus debug member offset/alignment emission; risk is strong dependence on target ABI and packing rules.
