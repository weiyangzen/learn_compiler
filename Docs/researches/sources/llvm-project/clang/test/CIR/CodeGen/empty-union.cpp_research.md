# Research: sources/llvm-project/clang/test/CIR/CodeGen/empty-union.cpp

Source group: `group-005057-d156c4a26775`
Grouped report: `Docs/researches/groups/group-005057-d156c4a26775_research.md`

## `sources/llvm-project/clang/test/CIR/CodeGen/empty-union.cpp`
C++ empty union counterpart where ABI rules require padding-backed storage, so CIR uses padded `!u8i` or `[16 x i8]` members. The file also checks a wrapper layout/global init path (`OuterWithEmpty`, `WrapEmpty`); the cited risk is querying alignment when a union’s “largest member” is effectively padding-only.
