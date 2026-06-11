# Research: sources/llvm-project/clang/test/Sema/warn-main-returns-bool-literal.cpp

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-main-returns-bool-literal.cpp`
C++11 test for `-Wmain` warning on returning a bool literal from `main`. It distinguishes literal `true` from `bool` variables and from unrelated invalid redefinitions. The file is narrowly about `return true;` diagnostics, not general `main` return typing.
