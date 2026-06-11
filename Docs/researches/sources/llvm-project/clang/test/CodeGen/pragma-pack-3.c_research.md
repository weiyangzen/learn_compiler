# Research: sources/llvm-project/clang/test/CodeGen/pragma-pack-3.c

Source group: `group-005773-2c105d421b7d`
Grouped report: `Docs/researches/groups/group-005773-2c105d421b7d_research.md`

## `sources/llvm-project/clang/test/CodeGen/pragma-pack-3.c`
Purpose: verifies packed union layout with nested struct under `#pragma pack(push, 2)`. Important symbols are union `command`, nested struct `menu`, and global `c`; dependency is Darwin x86/x86_64 layout. Integration role: another layout regression around packed unions containing pointers; risk is low but target-layout specific.
