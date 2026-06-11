# Research: sources/llvm-project/clang/test/Layout/aix-power-alignment-typedef.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-power-alignment-typedef.cpp`
Purpose: layout-dump tests for typedef-aligned `double` and aligned flexible-array typedefs/unions on AIX. Important symbols: `test1::Dbl`, `test2::DblArr`, `test3::DblArr`, `test4::Dbl`. Integration: validates aligned typedefs affect aggregate alignment/size, including array members in unions. Risk/study: the union size collapsing to alignment is the interesting edge.
