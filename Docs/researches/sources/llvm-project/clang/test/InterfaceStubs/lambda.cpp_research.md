# Research: sources/llvm-project/clang/test/InterfaceStubs/lambda.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/InterfaceStubs/lambda.cpp`
Purpose: checks that a global lambda object is surfaced as an object symbol in interface stubs on Itanium ABI. Important symbol: global `auto f = [](...) {}`. Integration: ensures variable of closure type is treated as exported object while lambda call operator internals are ignored. Risk/study: closure type naming is toolchain-specific, so only object emission is asserted.
