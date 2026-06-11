# Research: sources/llvm-project/clang/test/DebugInfo/CXX/line-if.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/line-if.cpp`
Tests line-table attribution for loop bodies, `if/else` bodies, and loop backedges across range-for, `while`, and `for` forms under `-gno-column-info`. Important symbols are the loop metadata nodes `!llvm.loop` and `DILocation`s `DBG1`..`DBG4`; risk is branch/continuation blocks inheriting the wrong source line, especially around `else` bodies and range-for desugaring.
