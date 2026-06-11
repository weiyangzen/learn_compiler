# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlslt.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmlslt.c`
- Purpose: tests `svqdmlslt`, the signed saturating doubling multiply-subtract long “top” variant.
- Important symbols/configuration: includes widening vector, scalar `_n_*`, and lane variants for `s16/s32/s64`, with legal boundary lane indices.
- Dependencies/integration: checks emission of `llvm.aarch64.sve.sqdmlslt.*` and `.lane.*`; splat generation is identical to sibling long-op tests.
- Risks/study notes: together with the `b/bt` files, this forms a visible matrix over half-selection and add/subtract behavior; failures here would typically mean builtin-to-intrinsic mapping drift.
