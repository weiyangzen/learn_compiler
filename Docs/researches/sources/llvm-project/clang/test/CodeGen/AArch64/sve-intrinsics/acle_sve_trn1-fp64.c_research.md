# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_trn1-fp64.c

Source group: `group-005143-727bbe61babf`
Grouped report: `Docs/researches/groups/group-005143-727bbe61babf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_trn1-fp64.c`
- Purpose: tests the `q`-suffixed transpose-first-half intrinsics (`svtrn1q`) enabled by `+f64mm`, across scalar-like lane types and bf16.
- Important symbols/config: `RUN` lines require `-target-feature +f64mm`; uses the overloaded-form macro but no SME attribute. Functions invoke `svtrn1q_*`, not plain `svtrn1_*`.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.trn1q.*`.
- Integration role: distinguishes the `q` ACLE surface from regular `trn1`, ensuring Clang selects the `trn1q` intrinsic family under the feature gate.
- Risks: because the file only checks positive lowering, it does not document diagnostics when `+f64mm` is absent. The naming overlap with plain `trn1` makes this a regression-sensitive area.
- Study notes: despite the filename, coverage spans integer, float, unsigned, and bf16 types; the “fp64” part is really about the feature gate and `q` variant availability.
