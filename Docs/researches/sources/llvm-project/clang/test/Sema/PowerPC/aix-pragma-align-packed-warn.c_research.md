# Research: sources/llvm-project/clang/test/Sema/PowerPC/aix-pragma-align-packed-warn.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/aix-pragma-align-packed-warn.c`
Purpose: warns that `#pragma align(packed)` layouts may not match old XL C/C++ on AIX. Important symbols are structs `A`, `B`, `C`, `D`, and `E`, with the warnings on `A` and `B`. Role: ABI-compatibility warning coverage for packing pragmas plus tricky bitfield layouts.
