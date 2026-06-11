# Research: sources/llvm-project/clang/test/CodeGen/2006-09-11-BitfieldRefCrash.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2006-09-11-BitfieldRefCrash.c`
Purpose: regression for accessing a small bitfield following a wide bitfield. Key symbol is `state_struct.valid : 2`; integration is load-mask extraction.
