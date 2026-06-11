# Research: sources/llvm-project/clang/test/Frontend/hexagon-target-basic.c

Source group: `group-005824-9066a5b0410c`
Grouped report: `Docs/researches/groups/group-005824-9066a5b0410c_research.md`

## `sources/llvm-project/clang/test/Frontend/hexagon-target-basic.c`
Purpose: regression test that any Hexagon compile no longer ICEs due to bad data layout. Integration is minimal target initialization; `int x;` only keeps the TU non-empty.
