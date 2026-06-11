# Research: sources/llvm-project/clang/test/CodeGenCXX/pragma-unroll.cpp

Source group: `group-005793-3b0d54551f78`
Grouped report: `Docs/researches/groups/group-005793-3b0d54551f78_research.md`

## `sources/llvm-project/clang/test/CodeGenCXX/pragma-unroll.cpp`
Core unroll-pragmas test for Clang spellings across loop forms, templates, macros, value-dependent expressions, and `0`/`1` semantics, plus a guard that unrelated integer loop hints like `vectorize_width(1)` keep normal behavior. This is the non-GCC companion to `pragma-gcc-unroll.cpp`.
