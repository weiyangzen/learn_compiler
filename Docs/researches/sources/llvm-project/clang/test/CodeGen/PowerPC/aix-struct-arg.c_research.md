# Research: sources/llvm-project/clang/test/CodeGen/PowerPC/aix-struct-arg.c

Source group: `group-005169-5f6076d474d1`
Grouped report: `Docs/researches/groups/group-005169-5f6076d474d1_research.md`

## `sources/llvm-project/clang/test/CodeGen/PowerPC/aix-struct-arg.c`
Purpose: exercises AIX byval lowering for many small, empty, over-aligned, and vector-containing structs; important symbols are `Zero` through `StructVector` and functions `arg0`..`arg10`, with checks on `byval` alignment and extra local copies for `Eight` and `OverAligned`; integration role is pinning ABI-visible argument passing for aggregates; risk/study note: the empty and under-8-byte cases are especially useful because they expose bitness-dependent default byval alignment.
