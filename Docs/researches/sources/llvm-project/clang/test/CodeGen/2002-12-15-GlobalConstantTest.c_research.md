# Research: sources/llvm-project/clang/test/CodeGen/2002-12-15-GlobalConstantTest.c

Source group: `group-005102-ffaacd1f28dd`
Grouped report: `Docs/researches/groups/group-005102-ffaacd1f28dd_research.md`

## `sources/llvm-project/clang/test/CodeGen/2002-12-15-GlobalConstantTest.c`
Purpose: checks constant vs mutable global emission. Important symbols are `const char *W`, `const int X`, `int Y`, `const char * const Z`; study note is linkage/constness mapping to LLVM globals.
