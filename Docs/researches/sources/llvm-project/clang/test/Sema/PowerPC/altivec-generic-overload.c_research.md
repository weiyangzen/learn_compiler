# Research: sources/llvm-project/clang/test/Sema/PowerPC/altivec-generic-overload.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/altivec-generic-overload.c`
Purpose: tests overload resolution between GNU vector typedefs and AltiVec keyword vector types. Important symbols are overloadable `convert1`/`convert2`, Power8-only `__int128` variants under `__POWER8_VECTOR__`, and ambiguous `convert2(av13/av14)`. Role: validates type canonicalization and overload sets for vector spellings.
