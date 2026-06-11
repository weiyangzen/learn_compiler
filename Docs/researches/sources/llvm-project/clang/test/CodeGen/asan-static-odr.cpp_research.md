# Research: sources/llvm-project/clang/test/CodeGen/asan-static-odr.cpp

Source group: `group-005751-d81bd8b0a1a9`
Grouped report: `Docs/researches/groups/group-005751-d81bd8b0a1a9_research.md`

## `sources/llvm-project/clang/test/CodeGen/asan-static-odr.cpp`
Purpose: confirms static globals do not use ODR indicators or aliases under ASan when ODR indicators are disabled. Important symbol is `static int global` plus metadata global `@0`. Integration role is ASan global registration for internal linkage; risk is treating internal globals like externally-linkable ODR candidates.
