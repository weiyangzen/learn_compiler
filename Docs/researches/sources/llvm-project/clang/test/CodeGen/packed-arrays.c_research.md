# Research: sources/llvm-project/clang/test/CodeGen/packed-arrays.c

Source group: `group-005772-78372921834f`
Grouped report: `Docs/researches/groups/group-005772-78372921834f_research.md`

## `sources/llvm-project/clang/test/CodeGen/packed-arrays.c`
Purpose: tests alignment and load behavior for packed array members versus packed structs and mixed-packed layouts.  
Important symbols/configuration: `s0`-`s3`, globals computing `__alignof`, accessors `f0_*` through `f4`; comments note intentional GCC incompatibilities for `s1`.  
Dependencies/integration: record layout, member alignment computation, and load alignment selection in IR.  
Risks/study notes: important nuance: packing an array member changes the member alignment but not always the alignment of its element type or the whole struct.
