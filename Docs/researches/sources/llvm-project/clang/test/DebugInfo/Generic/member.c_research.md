# Research: sources/llvm-project/clang/test/DebugInfo/Generic/member.c

Source group: `group-005802-9949ec4eac10`
Grouped report: `Docs/researches/groups/group-005802-9949ec4eac10_research.md`

## `sources/llvm-project/clang/test/DebugInfo/Generic/member.c`
Purpose: smoke test that struct members produce `DW_TAG_member` in emitted debug info. Important symbols are `struct A { int x; } a;`. Integration is minimal member-type emission; risk is negligible.
