# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-vget-hilo.c

Source group: `group-005110-a28f7d86d890`
Grouped report: `Docs/researches/groups/group-005110-a28f7d86d890_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-vget-hilo.c`
- Purpose: tests `vget_high_*` and `vget_low_*` extraction intrinsics over common NEON element types.
- Configuration: `+neon`, `mem2reg`, Linux AArch64 triple.
- Important symbols: `test_vget_high_*` and `test_vget_low_*`; all checks are `shufflevector` slices selecting upper or lower halves.
- Dependencies: `<arm_neon.h>` and baseline NEON vector typing.
- Integration role: validates that split-vector operations remain structural shuffles rather than scalarized extracts/inserts.
- Risks: minimal, though exact shuffle masks are ABI-visible for test purposes and can break if frontend canonicalization changes.
- Study notes: compare with `neon-vcombine.c`; together they show the expected IR round-trip between combine and split helpers.
