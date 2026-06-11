# Research: sources/llvm-project/clang/test/Layout/aix-no-unique-address-with-double.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-no-unique-address-with-double.cpp`
Purpose: tests AIX layout behavior for `[[no_unique_address]]` with empty and non-empty members around `double`. Important symbols: `Empty`, `A`, then structs `B/B1`, `C/C1`, `D/D1`, `E`, `F`. Integration: checks when empty-member elision can or cannot reuse storage under AIX double-alignment rules. Risk/study: compare `B` versus `C` to see destructor/non-unique-address effects on padding and preferred alignment.
