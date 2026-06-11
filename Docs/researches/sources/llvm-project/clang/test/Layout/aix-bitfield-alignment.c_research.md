# Research: sources/llvm-project/clang/test/Layout/aix-bitfield-alignment.c

Source group: `group-005833-fc5e0dfb02f5`
Grouped report: `Docs/researches/groups/group-005833-fc5e0dfb02f5_research.md`

## `sources/llvm-project/clang/test/Layout/aix-bitfield-alignment.c`
Purpose: comprehensive AIX C/C++ bitfield layout matrix under default, `#pragma align(packed)`, `#pragma pack`, zero-width bitfields, aligned typedefs, enum underlying types, and aligned bitfields. Important symbols: structs `A` through `I`, typedefs like `mySHORT`, `myLONG`, and many `sizeof` anchors. Integration: validates AST record-layout logic for XCOFF targets across 32/64-bit. Risks/study: this is dense ABI-spec coverage; the critical study points are zero-width bitfield alignment and pragma/attribute precedence.
