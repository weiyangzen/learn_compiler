# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmin.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmin.c`
- Purpose/config: Predicated bf16 minimum tests for SVE/SME environments with `+sve-b16b16`.
- Important symbols/deps: Uses the same macro/streaming scaffold as other bf16 arithmetic files; expected IR is `llvm.aarch64.sve.fmin.*` or `fmin.u.*`, with scalar `_n_` forms materialized through bf16 splats.
- Integration/risk/study notes: Good regression coverage for predicate modes and scalar broadcasts on bf16 min operations. As with `bfmax`, NaN-specific alternate semantics are not represented here; those are separated into `bfminnm`.
