# Research: sources/llvm-project/clang/test/Sema/align-x86-abi7.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/align-x86-abi7.c`
ABI-compatibility check for i386 Darwin with `-fclang-abi-compat=7`. `CHECK_ALIGNMENT` asserts `__alignof__` and `_Alignof` are all 8 for doubles, long longs, an array typedef, and a large enum under the old compatibility mode. Integration is with historical ABI emulation.
