# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlslb.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlslb.c`
- Purpose: validates `svqdmlslb`, the signed saturating doubling multiply-subtract long “bottom” variant.
- Important symbols/configuration: includes widening vector, scalar `_n_*`, and lane forms across `s16/s32/s64`; lane tests again use edge legal indices.
- Dependencies/integration: asserts lowering to `llvm.aarch64.sve.sqdmlslb.*` and `.lane.*`; broadcast patterns for scalar forms mirror the accumulate-long tests.
- Risks/study notes: this file mainly distinguishes subtract-long lowering from accumulate-long lowering; it does not test semantic differences beyond intrinsic selection in IR.
