# Research: sources/llvm-project/clang/test/Parser/altivec-non-type-vector.c

Source group: `group-006019-712e0a0755ad`
Grouped report: `Docs/researches/groups/group-006019-712e0a0755ad_research.md`

## `sources/llvm-project/clang/test/Parser/altivec-non-type-vector.c`
Purpose: confirms `vector` remains context-sensitive in declarations and does not block a function named `vector`. `int vector(void);` coexists with `vector unsigned int v = {0};` inside `test`. Integration role is disambiguation between identifiers and AltiVec type introducers.
