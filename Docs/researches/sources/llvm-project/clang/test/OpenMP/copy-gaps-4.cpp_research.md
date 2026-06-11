# Research: sources/llvm-project/clang/test/OpenMP/copy-gaps-4.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/copy-gaps-4.cpp`
Purpose: regression for hidden padding after a small field (`char z`) inside a mapped aggregate. Important symbols are `struct S` with `char z`, derived `T`, and mapping `v, v.y, v.z, v.a`. Dependencies are ABI padding/layout knowledge and gap-size materialization. Integration role: checks that padding after `z` is treated as a separate dynamic region and included in map-size synthesis. Study note: this explicitly distinguishes semantic field adjacency from physical storage adjacency.
