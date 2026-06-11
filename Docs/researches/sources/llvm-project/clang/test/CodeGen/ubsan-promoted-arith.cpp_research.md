# Research: sources/llvm-project/clang/test/CodeGen/ubsan-promoted-arith.cpp

Source group: `group-005776-1bf0a72588ea`
Grouped report: `Docs/researches/groups/group-005776-1bf0a72588ea_research.md`

## `sources/llvm-project/clang/test/CodeGen/ubsan-promoted-arith.cpp`
Purpose: checks sanitizer decisions after integer promotions in C++. Functions `add*`, `sub*`, `mul*`, `div*`, `rem*`, `inc*`, and `vrem` span `char`, `uchar`, `ushort`, enums, and vectors; the study point is that the sanitizer follows the promoted operation type, not just the source spelling.
