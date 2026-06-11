# Research: sources/llvm-project/clang/test/DebugInfo/CXX/loops.cpp

Source group: `group-005801-3e2dfa436307`
Grouped report: `Docs/researches/groups/group-005801-3e2dfa436307_research.md`

## `sources/llvm-project/clang/test/DebugInfo/CXX/loops.cpp`
Checks loop metadata and line locations for range-for, `while`, nested loops, and loop end/start markers when full column info is present. It depends on `!llvm.loop` metadata plus `DILocation` columns, and it helps catch subtle regressions where loop start/end lines or nested-loop backedges collapse onto the wrong source coordinate.
