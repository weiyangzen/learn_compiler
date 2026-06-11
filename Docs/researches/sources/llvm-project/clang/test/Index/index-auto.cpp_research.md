# Research: sources/llvm-project/clang/test/Index/index-auto.cpp

Source group: `group-005830-76f4619c8f1c`
Grouped report: `Docs/researches/groups/group-005830-76f4619c8f1c_research.md`

## `sources/llvm-project/clang/test/Index/index-auto.cpp`
C++20 indexing of deduced `auto` and constrained `auto`. The concept `Decrementable` is applied to both variable `j` and function `bar`, alongside plain `auto i` and `auto foo()`. Integration checks that constrained `auto` produces both the declaration and a `TemplateRef` back to the concept; requires `-std=gnu++20`.
