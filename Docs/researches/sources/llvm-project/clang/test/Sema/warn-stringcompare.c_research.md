# Research: sources/llvm-project/clang/test/Sema/warn-stringcompare.c

Source group: `group-006060-b3a6baba302d`
Grouped report: `Docs/researches/groups/group-006060-b3a6baba302d_research.md`

## `sources/llvm-project/clang/test/Sema/warn-stringcompare.c`
Checks warnings for direct comparison against string literals in C and C++, including macro-expanded literals. C++ adds array-comparison warnings, and C++26 upgrades them to errors; the Clang string-comparison warning remains layered on top. This is both a portability and language-standard transition test.
