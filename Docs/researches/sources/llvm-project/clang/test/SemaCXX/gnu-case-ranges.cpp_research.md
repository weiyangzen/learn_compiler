# Research: sources/llvm-project/clang/test/SemaCXX/gnu-case-ranges.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/gnu-case-ranges.cpp`
Purpose: acceptance test for GNU case ranges in C++ `switch`. Symbols/config: enum `E` and `case two ... two + 1:`. Dependencies/integration: simple extension coverage under `-Wno-covered-switch-default`. Risks/study: no negative coverage; it just locks support.
