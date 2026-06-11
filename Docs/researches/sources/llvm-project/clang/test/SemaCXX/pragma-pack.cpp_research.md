# Research: sources/llvm-project/clang/test/SemaCXX/pragma-pack.cpp

Source group: `group-006075-0e2045f50a82`
Grouped report: `Docs/researches/groups/group-006075-0e2045f50a82_research.md`

## `sources/llvm-project/clang/test/SemaCXX/pragma-pack.cpp`
Record-layout tests for `#pragma pack(push,1/2)` across inheritance and templates. `Sub` sizes and `__alignof(X<...>)` assertions are the key ABI checks. Integration is layout computation under active packing pragmas.
