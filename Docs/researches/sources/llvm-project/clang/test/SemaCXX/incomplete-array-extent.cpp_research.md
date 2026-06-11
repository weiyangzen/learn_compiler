# Research: sources/llvm-project/clang/test/SemaCXX/incomplete-array-extent.cpp

Source group: `group-006073-b0c1ccc398ae`
Grouped report: `Docs/researches/groups/group-006073-b0c1ccc398ae_research.md`

## `sources/llvm-project/clang/test/SemaCXX/incomplete-array-extent.cpp`
Purpose: confirms bad builtin syntax in `__array_extent` is diagnosed cleanly. Symbols/config: `return __array_extent(int, );`. Dependencies/integration: parser recovery test for a Clang builtin. Risks/study: minimal.
