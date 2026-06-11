# Research: sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-08b.c

Source group: `group-005720-bd48c862d319`
Grouped report: `Docs/researches/groups/group-005720-bd48c862d319_research.md`

## `sources/llvm-project/clang/test/CodeGen/SystemZ/vec-abi-gnuattr-08b.c`
- Purpose: narrow-vector analogue of `08`, using an 8-byte vector inside a single-element struct.
- Important symbols/config: `typedef ... v2i32`, `struct S { v2i32 B; };`, external `bar(struct S)`.
- Dependencies/integration: combines nested-record scanning with non-16-byte vector widths.
- Risks/study notes: likely aimed at preventing an implementation that only checks wide vector records.
