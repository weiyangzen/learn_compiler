# Research: sources/llvm-project/clang/test/Sema/array-size-64.c

Source group: `group-006046-001ddfd99e94`
Grouped report: `Docs/researches/groups/group-006046-001ddfd99e94_research.md`

## `sources/llvm-project/clang/test/Sema/array-size-64.c`
Array-size overflow test on 64-bit Darwin. It rejects enormous multidimensional arrays and a `typedef char a[1LL<<61]`, then uses `sizeof(a)` in a later typedef to ensure analysis survives prior failure. Integration is size computation overflow/limit handling.
