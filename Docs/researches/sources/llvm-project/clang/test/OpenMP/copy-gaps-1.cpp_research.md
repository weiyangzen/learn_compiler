# Research: sources/llvm-project/clang/test/OpenMP/copy-gaps-1.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/copy-gaps-1.cpp`
Purpose: offload mapping regression for aggregate members with “gaps” created by partially mapped struct fields and pointer members. Important symbols are `struct S`, derived `struct T`, local `T v`, and the explicit `map(tofrom: v, v.x, v.y, v.z, v.p1[:8], v.a, v.b, v.c)` clause. Dependencies are libomptarget map-entry generation, inheritance-aware layout analysis, and `__tgt_target_kernel` argument packing. Integration role: verifies constant maptype arrays plus dynamic size fills for the whole object, the `p1/p2` interior region, and end padding after `c`. Risk/study note: this is highly layout-sensitive; field order, inheritance padding, and attach entries for `v.p1[:8]` are the core behaviors under test.
