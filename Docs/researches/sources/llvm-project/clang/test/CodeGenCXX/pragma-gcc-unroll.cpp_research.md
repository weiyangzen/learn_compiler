# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-gcc-unroll.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-gcc-unroll.cpp`
Front-end coverage for `#pragma GCC unroll` / `nounroll` across `while`, `do`, `for`, range-for, templates, macros, and value-dependent expressions, including `0` special-casing and `-fno-unroll-loops` immunity. Integration role is GCC-compat pragma parsing into LLVM loop metadata.
