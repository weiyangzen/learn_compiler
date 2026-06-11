# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_tbx.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_tbx.c`
- Purpose/config: Covers `svtbx_*`, the table extension lookup with fallback vector, under `+sve +sve2` and ABI-compat mode.
- Important symbols/deps: Uses `SVE_ACLE_FUNC` with scalar vector data rather than tuples; tests integer, float, and bf16 families and expects `llvm.aarch64.sve.tbx.*`.
- Integration/risk/study notes: The key integration point is preservation of the explicit fallback operand in IR, unlike `tbl2`. There is no masking variant here, so fallback semantics are only represented by operand order in the intrinsic call.
