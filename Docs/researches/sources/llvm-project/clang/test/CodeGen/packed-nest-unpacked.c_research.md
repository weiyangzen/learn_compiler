# Research: sources/llvm-project/clang/test/CodeGen/packed-nest-unpacked.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/packed-nest-unpacked.c`
Purpose: verifies accesses/copies of unpacked nested structs and bitfields inside packed outer structs use byte-aligned memcpy/load/store sequences.  
Important symbols/configuration: `struct X`, packed `struct Y`, `g`, tests `test1`-`test10`, plus bitfield variants `XBitfield`, `YBitfield`, `TBitfield`.  
Dependencies/integration: aggregate copy lowering, return-by-value handling, packed-member addressing, and bitfield access alignment.  
Risks/study notes: a practical ABI test for “packed outer, normal inner” cases; IR often uses `align 1` memcpy even when the inner type’s natural alignment is larger.
