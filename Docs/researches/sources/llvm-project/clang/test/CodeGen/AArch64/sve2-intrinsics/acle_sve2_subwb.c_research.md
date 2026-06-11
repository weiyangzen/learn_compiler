# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subwb.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subwb.c`
- Purpose/config: Verifies SVE2 “subtract widen bottom” ACLE builtins `svsubwb_*` for signed and unsigned element sizes without ABI-compat flags, in both C and C++.
- Important symbols/deps: Tests `svsubwb_{s,u}{16,32,64}` and scalar `_n_` forms through `SVE_ACLE_FUNC`; `<arm_sve.h>` tuple-free vector types lower to `llvm.aarch64.sve.ssubwb.*` / `usubwb.*`.
- Integration/risk/study notes: Confirms correct mixed-width operand lowering where `op1` is already widened and `op2` is narrower. Scalar coverage only checks broadcast formation; no checks exist for top-half variants or predicate-controlled semantics.
