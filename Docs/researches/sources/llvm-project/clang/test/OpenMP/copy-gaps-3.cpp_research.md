# Research: sources/llvm-project/clang/test/OpenMP/copy-gaps-3.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/copy-gaps-3.cpp`
Purpose: regression for the no-gap case when selected mapped members are adjacent across a base/derived boundary (`v.z` followed by `v.a`). Important symbols are `S`, `T`, and mapping `v, v.y, v.z, v.a`. Dependencies are struct layout analysis and offload map coalescing. Integration role: ensures the compiler does not invent a gap between contiguous fields and therefore needs only three dynamic size entries instead of four. Risk/study note: this is a boundary-condition companion to the previous tests.
