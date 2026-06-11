# Research: sources/llvm-project/clang/test/SemaCXX/Float16.cpp

Source group: `group-006061-fedbe540761f`
Grouped report: `Docs/researches/groups/group-006061-fedbe540761f_research.md`

## `sources/llvm-project/clang/test/SemaCXX/Float16.cpp`
Target-support test for `_Float16` in C++ across several triples. It verifies both type declaration and `F16` literal suffix acceptance when `HAVE` is defined, making it a compact map of where Clang exposes the type in Sema.
