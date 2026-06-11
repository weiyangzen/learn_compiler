# Research: sources/llvm-project/clang/test/Layout/itanium-pack-and-align.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/itanium-pack-and-align.cpp`
Purpose: verifies Itanium ABI layout when `packed` and stronger alignment are combined via GNU attributes and `alignas`. Important symbols: `S`, `T`, globals `s`, `t`. Integration: confirms both forms yield the same packed internal offsets but overall alignment/size of 8. Risk/study: good contrast against AIX tests; here the interest is generic Itanium record-layout semantics rather than target-specific power alignment.
