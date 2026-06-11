# Research: sources/llvm-project/clang/test/CodeGen/no-bitfield-type-align.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/no-bitfield-type-align.c`
Purpose: validates `-fno-bitfield-type-align` record layout and emitted accesses for zero-width `unsigned short` bitfields packed into a 32-bit storage unit with byte alignment.  
Important symbols/configuration: `struct S`, `-fdump-record-layouts-simple`, and `test_zero_width_bitfield`; checks both layout metadata and exact load/mask/shift/store IR with `align 1`.  
Dependencies/integration: exercises AST layout, CodeGen bitfield storage selection, and ABI-sensitive zero-width bitfield rules.  
Risks/study notes: good reference for how Clang collapses nominally `short` bitfields into wider storage under this flag; failures likely indicate ABI or layout regressions.
