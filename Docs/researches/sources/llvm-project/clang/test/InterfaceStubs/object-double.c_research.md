# Research: sources/llvm-project/clang/test/InterfaceStubs/object-double.c

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/object-double.c`
Purpose: expected-failing negative test for object size mismatch during merge. Important symbol: `float data = 42.0;` conflicting with `int data` from `object.c`. Integration: documents missing type-info/weak-resolution detail in llvm-ifs; currently `XFAIL`. Risk/study: this is a known limitation fixture, not stable behavior.
