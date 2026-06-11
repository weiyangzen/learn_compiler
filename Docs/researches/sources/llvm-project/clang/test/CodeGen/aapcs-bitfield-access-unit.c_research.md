# Research: sources/llvm-project/clang/test/CodeGen/aapcs-bitfield-access-unit.c

Source group: `group-005736-0bcbeaec570c`
Grouped report: `Docs/researches/groups/group-005736-0bcbeaec570c_research.md`

## `sources/llvm-project/clang/test/CodeGen/aapcs-bitfield-access-unit.c`
Purpose: Dump-record-layout regression for AAPCS bitfield storage-unit decisions, with and without `-faapcs-bitfield-width`. Important symbols/config: structs `st0`-`st19`, including volatile, packed, zero-width bitfields, and mixed underlying types; checks `CGBitFieldInfo` storage size/offset. Dependencies/integration: ARM/Thumb big- and little-endian triples, `-fdump-record-layouts-simple`; only layout metadata is examined. Risks/study notes: valuable for frontend ABI layout rules, especially how declared type, volatility, packing, and zero-width fields change storage unit selection.
