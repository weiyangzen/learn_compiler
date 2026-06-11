# Research: sources/llvm-project/clang/test/OpenMP/copy-gaps-2.cpp

Source group: `group-005846-0c612ad62ca0`
Grouped report: `Docs/researches/groups/group-005846-0c612ad62ca0_research.md`

## `sources/llvm-project/clang/test/OpenMP/copy-gaps-2.cpp`
Purpose: similar copy-gap regression, but with an intermediate base `M` to force disjoint uncovered regions on both sides of selected members. Important symbols are `S`, `M`, `T`, and mapping `v, v.y, v.z, v.a`. Dependencies are inheritance layout reasoning and dynamic size synthesis for uncovered regions. Integration role: checks four non-constant size entries: full struct, region covering `v.x`, region covering `v.mid`, and region covering trailing `v.b`/`v.c`. Study note: compared with `copy-gaps-1.cpp`, this isolates gap computation without pointer attachment noise.
