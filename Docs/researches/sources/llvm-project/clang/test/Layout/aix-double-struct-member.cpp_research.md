# Research: sources/llvm-project/clang/test/Layout/aix-double-struct-member.cpp

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-double-struct-member.cpp`
Purpose: large AIX layout suite for doubles in members, bases, unions, empty bases, zero-length arrays, and pragma-pack interactions. Important symbols: namespaces `test1`..`test11` with many structs/unions such as `DoubleFirst`, `IntFirst`, `UnionStruct`, `S`, `EmptyDer`, `B`, `D`, `F`, `G`. Integration: validates AIX “power” alignment and preferred alignment propagation in varied aggregate patterns. Risks/study: strong ABI-reference file; follow namespace by namespace rather than as one case.
