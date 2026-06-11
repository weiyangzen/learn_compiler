# Research: sources/llvm-project/clang/test/Sema/arm-darwin-aapcs.cpp

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/arm-darwin-aapcs.cpp`
Positive ABI compatibility check for Darwin embedded targets using AAPCS with iOS-style headers. It proves `size_t` as `unsigned long` still works for `malloc` and `operator new`. Integration is target ABI/header interoperability rather than semantics of allocation itself.
