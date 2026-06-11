# Research: sources/llvm-project/clang/test/InterfaceStubs/object-float.c

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/object-float.c`
Purpose: negative merge test for object size mismatch. Important symbol: `double data = 42.0;` versus `int data` in `object.c`. Integration: confirms merge catches differing object sizes. Risk/study: straightforward ABI conflict case.
