# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmullt.c

Source group: `group-005151-6dbf77f51f7f`
Grouped report: `Docs/researches/groups/group-005151-6dbf77f51f7f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_qdmullt.c`
- Purpose: validates signed saturating doubling multiply-long “top” builtin `svqdmullt`.
- Important symbols/configuration: same matrix as `qdmullb` but for top-half selection; includes vector, scalar `_n_*`, and lane forms.
- Dependencies/integration: asserts lowering to `llvm.aarch64.sve.sqdmullt.*` and `.lane.*`; scalar operands are broadcast before the intrinsic call.
- Risks/study notes: paired with `qdmullb.c`, this confirms that half-selection affects intrinsic spelling only at IR level in these tests; no negative tests for lane validation appear.
