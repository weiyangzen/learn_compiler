# Research: sources/llvm-project/clang/test/CodeGen/2008-01-07-UnusualIntSize.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2008-01-07-UnusualIntSize.c`
Purpose: verifies operations on a 33-bit bitfield truncate correctly before arithmetic. Important symbols are `struct s { unsigned long long u33:33; } a,b;` and checked mask `8589934591`; integration is non-power-of-two integer width lowering.
