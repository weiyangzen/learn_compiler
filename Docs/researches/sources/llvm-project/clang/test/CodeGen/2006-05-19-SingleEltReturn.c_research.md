# Research: sources/llvm-project/clang/test/CodeGen/2006-05-19-SingleEltReturn.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2006-05-19-SingleEltReturn.c`
Purpose: ABI test for returning and passing aggregates that contain a single double nested inside another struct. Important symbols are `struct X`, `struct Y`, `bar`, `foo`, and x86_32 `sret` checks; integration is concrete calling convention lowering.
