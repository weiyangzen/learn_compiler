# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_pmullt.c

Source group: `group-005150-7e2c2641f240`
Grouped report: `Docs/researches/groups/group-005150-7e2c2641f240_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_pmullt.c`
- Purpose: Top-half polynomial multiply-long coverage, mirroring `pmullb.c`.
- Important symbols/configuration: Same overloaded-form macro and SVE2 run setup as `pmullb.c`.
- Dependencies/integration: `svpmullt_pair_*` lowers to `llvm.aarch64.sve.pmullt.pair.*`; widened return helpers (`u16/u64`) are implemented via the pair intrinsic plus `bitcast`. `_n_` forms broadcast scalars first.
- Risks/study notes: The main check is correct use of the `pmullt` intrinsic family rather than `pmullb`. Like `pmullb.c`, this is valuable for understanding frontend reinterpretation of polynomial pair results.
