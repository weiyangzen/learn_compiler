# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmls.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2p1-intrinsics/acle_sve2p1_bfmls.c`
- Purpose/config: Companion bf16 fused multiply-subtract test suite for `svmls`, structured like `bfmla` with `_m/_z/_x` and scalar `_n_` forms.
- Important symbols/deps: Expects lowering to `llvm.aarch64.sve.fmls.*` / `fmls.u.*`; `MODE_ATTR` keeps the builtins valid in SME streaming mode, and scalar bf16 operands are expanded with splats.
- Integration/risk/study notes: Useful for guarding opcode selection and operand ordering where add/sub forms are easy to confuse. The file remains purely IR-mapping coverage and does not test lane-immediate variants.
