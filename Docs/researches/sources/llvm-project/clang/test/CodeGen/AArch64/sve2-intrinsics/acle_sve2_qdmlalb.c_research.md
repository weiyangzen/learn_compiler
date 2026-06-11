# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlalb.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlalb.c`
- Purpose: tests `svqdmlalb` family, the signed saturating doubling multiply-accumulate long “bottom” variant.
- Important symbols/configuration: covers widening destinations `s16/s32/s64`, scalar third-operand splat forms (`_n_*`), and lane forms for widened vector pairs with explicit lane indices (`0/7` for 16-bit sources, `0/3` for 32-bit sources).
- Dependencies/integration: checks lowering to `llvm.aarch64.sve.sqdmlalb.*` and `.lane.*`; scalar forms rely on `insertelement` plus `shufflevector` splats; no predication path is present.
- Risks/study notes: useful for studying SVE2 widening semantics from narrow inputs to wider accumulators; lane coverage hits boundary values but not invalid lanes or diagnostics.
