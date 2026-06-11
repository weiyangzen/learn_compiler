# Research: sources/llvm-project/clang/test/CodeGen/2008-01-28-UnionSize.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-01-28-UnionSize.c`
Purpose: compile-only regression for nested packed anonymous unions/structs representing a wireless header. Important symbols are `bcm43xx_plcp_hdr6`, `bcm43xx_txhdr`; risk is packed anonymous aggregate sizing.
