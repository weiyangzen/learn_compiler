# Research: sources/llvm-project/clang/test/Layout/aix-bitfield-alignment.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-bitfield-alignment.cpp`
Purpose: C++-specific AIX bitfield layout test for `bool` and scoped-enum bitfields. Important symbols: `A` with `bool b:3`, `B` with `Bool b:1`, and enum `LL`. Integration: ensures C++ bitfield base types still map to AIX layout rules. Risk/study: narrow but important because `bool`/enum-class handling can diverge from plain integral types.
