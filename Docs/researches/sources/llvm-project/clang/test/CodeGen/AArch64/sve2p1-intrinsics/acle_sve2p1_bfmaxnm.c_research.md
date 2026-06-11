# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmaxnm.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmaxnm.c`
- Purpose/config: Same structure as `bfmax`, but for numeric-max semantics via `svmaxnm` bf16 builtins.
- Important symbols/deps: Checks route to `llvm.aarch64.sve.fmaxnm.*` / `fmaxnm.u.*`; `_m/_z/_x` and scalar `_n_` forms are all present, gated by `MODE_ATTR` when SME is available.
- Integration/risk/study notes: The important distinction from `bfmax` is intrinsic family selection (`fmaxnm` vs `fmax`), which affects NaN handling. This file stays purely at codegen-selection level and does not compare numeric outcomes.
