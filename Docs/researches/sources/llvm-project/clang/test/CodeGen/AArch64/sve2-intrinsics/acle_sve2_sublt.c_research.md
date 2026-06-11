# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sublt.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sublt.c`
- Purpose/config: Verifies `svsublt`/`svsublt_u*` lowering for SVE2 widening subtract-long “top” operations across C/C++ and overloaded/non-overloaded forms, with ABI-compat mode enabled.
- Important symbols/deps: Uses the shared `SVE_ACLE_FUNC` macro and `<arm_sve.h>` types; covers signed and unsigned vector forms plus `_n_` scalar forms. Checks map to `llvm.aarch64.sve.ssublt.*` or `llvm.aarch64.sve.usublt.*`.
- Integration/risk/study notes: Confirms type-directed intrinsic selection and scalar splat formation. It does not test predicate variants or invalid overload resolution; unsigned behavior is only validated through intrinsic name selection, not numerical examples.
