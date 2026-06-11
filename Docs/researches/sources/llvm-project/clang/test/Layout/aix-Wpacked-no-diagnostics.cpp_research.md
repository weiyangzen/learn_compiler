# Research: sources/llvm-project/clang/test/Layout/aix-Wpacked-no-diagnostics.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-Wpacked-no-diagnostics.cpp`
Purpose: complementary AIX packed-layout test where no warnings are expected. Important symbols: packed `Q` with `aligned(4)` double and derived `QQ`. Integration: validates packed/aligned interaction in layout dumps. Risk/study: compares base and derived layout under AIX-specific alignment rules.
