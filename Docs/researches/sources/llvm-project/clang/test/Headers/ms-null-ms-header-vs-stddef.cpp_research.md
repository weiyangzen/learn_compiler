# Research: sources/llvm-project/clang/test/Headers/ms-null-ms-header-vs-stddef.cpp

Source group: `group-005825-171d2fe05841`
Grouped report: `Docs/researches/groups/group-005825-171d2fe05841_research.md`

## `sources/llvm-project/clang/test/Headers/ms-null-ms-header-vs-stddef.cpp`
- Purpose: Regression for interaction between MS-style `__null` annotations and `<stddef.h>`.
- Notes: It verifies that an empty macro definition of `__null` does not break parsing of annotated pointer types and does not interfere with `NULL`.
