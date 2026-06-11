# Research: sources/llvm-project/clang/test/CodeGen/tbaa.cpp

Source group: `group-005775-682b8a5fba0b`
Grouped report: `Docs/researches/groups/group-005775-682b8a5fba0b_research.md`

## `sources/llvm-project/clang/test/CodeGen/tbaa.cpp`
Purpose: C++/typedef-struct analogue of the struct/class TBAA tests, focused on nested records, same-layout but distinct names, zero-length bitfields, and path-sensitive field identity. `g`–`g15` compare stores to related subobjects under old and new struct-path schemes. Risk is alias metadata becoming too coarse in nested aggregates or too fine across nominally aliasable typedef-equivalent types.
