# Research: sources/llvm-project/clang/test/CodeGenCXX/scoped-enums.cpp

Source group: `group-005794-ac6c95118eb8`
Grouped report: `Docs/researches/groups/group-005794-ac6c95118eb8_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/scoped-enums.cpp`
Small test for C++11 scoped enums (`enum class` and `enum struct`) plus signed comparison behavior for an explicitly `int`-based enum. The key check is that `PR17103` compares with signed `<`, not unsigned.
