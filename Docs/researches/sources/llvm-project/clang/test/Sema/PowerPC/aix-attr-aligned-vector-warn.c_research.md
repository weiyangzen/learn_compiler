# Research: sources/llvm-project/clang/test/Sema/PowerPC/aix-attr-aligned-vector-warn.c

Source group: `group-006041-20cea94e63dc`
Grouped report: `Docs/researches/groups/group-006041-20cea94e63dc_research.md`

## `sources/llvm-project/clang/test/Sema/PowerPC/aix-attr-aligned-vector-warn.c`
Purpose: warns on under-aligned AltiVec objects and on passing them to a 16-byte-aligned parameter. Important symbols are `UnderAlignedVI`, globals `TypedefedGlobal`/`V`, and `escape(&TypedefedLocal)`. Role: checks minimum-alignment enforcement for vector types on AIX.
