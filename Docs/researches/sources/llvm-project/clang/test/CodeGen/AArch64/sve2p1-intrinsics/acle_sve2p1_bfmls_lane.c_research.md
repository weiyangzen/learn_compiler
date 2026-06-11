# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmls_lane.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmls_lane.c`
- Purpose/config: Lane-immediate bf16 FMLS tests for SVE2.1, paralleling `bfmla_lane`.
- Important symbols/deps: Functions use immediate indices `1`, `3`, and `7`; expected IR calls are `llvm.aarch64.sve.fmls.lane.nxv8bf16` with the encoded lane literal.
- Integration/risk/study notes: The file isolates immediate-lane lowering for subtractive fused multiply forms. Like the FMLA lane file, it checks only valid constants and does not cover predicated or scalar-broadcast variants.
