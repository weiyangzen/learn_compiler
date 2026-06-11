# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmla.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmla.c`
- Purpose/config: Tests bf16 fused multiply-add builtins `svmla` with predicate modes and scalar third-operand forms, under `+sve-b16b16` and optional SME streaming.
- Important symbols/deps: `MODE_ATTR` supports streaming-mode parsing; checks validate `llvm.aarch64.sve.fmla.*` / `fmla.u.*`, plus bf16 scalar splats for `_n_` forms. IR normalization through `opt` removes O0 noise.
- Integration/risk/study notes: This is a representative multi-operand ACLE lowering test, useful for catching operand ordering bugs. It only samples vector-wide forms; lane-immediate behavior is split into a dedicated file.
