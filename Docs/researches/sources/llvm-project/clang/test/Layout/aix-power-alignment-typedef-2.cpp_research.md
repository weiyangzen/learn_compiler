# Research: sources/llvm-project/clang/test/Layout/aix-power-alignment-typedef-2.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-power-alignment-typedef-2.cpp`
Purpose: IR test for how typedef-applied alignment attributes differ from struct-applied alignment attributes on AIX. Important symbols: `test1::S`/`SS` and `test2::S`/`SS`, plus global `ss`. Integration: confirms typedef alignment can lower object alignment, whereas struct alignment attribute preserves natural type alignment. Risk/study: useful distinction between type alias and record declaration attributes.
