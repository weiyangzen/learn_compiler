# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlalt.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlalt.c`
- Purpose: tests `svqdmlalt`, the signed saturating doubling multiply-accumulate long “top” variant.
- Important symbols/configuration: covers widening vector forms, scalar `_n_*` forms, and lane-indexed variants with boundary lane values (`0/7` for 16-bit, `0/3` for 32-bit).
- Dependencies/integration: checks `llvm.aarch64.sve.sqdmlalt.*` and `.lane.*` emission; scalar variants confirm Clang rewrites scalar operands into broadcast vectors before lowering.
- Risks/study notes: complements `qdmlalb.c` by checking the alternate half selection; together they show how ACLE surface names map onto distinct SVE2 intrinsics.
