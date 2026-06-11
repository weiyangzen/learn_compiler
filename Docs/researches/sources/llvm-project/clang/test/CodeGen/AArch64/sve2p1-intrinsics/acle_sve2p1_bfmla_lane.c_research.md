# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmla_lane.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmla_lane.c`
- Purpose/config: Verifies unpredicated bf16 lane FMLA builtins with explicit immediate lane indices under `+sve2 +sve2p1 +sve-b16b16`.
- Important symbols/deps: Three test functions pass lane indices `1`, `3`, and `7`; `FileCheck` expects `llvm.aarch64.sve.fmla.lane.nxv8bf16(..., i32 imm)`.
- Integration/risk/study notes: This is immediate-encoding coverage rather than predicate-policy coverage. Only valid lane values are sampled, so out-of-range diagnostic behavior is not visible here.
