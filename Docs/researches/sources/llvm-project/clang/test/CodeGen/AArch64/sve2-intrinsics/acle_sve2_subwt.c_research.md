# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subwt.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_subwt.c`
- Purpose/config: Companion CodeGen coverage for SVE2 `svsubwt_*` “subtract widen top” forms, built with `+sve +sve2` in C/C++ and overloaded modes.
- Important symbols/deps: Covers signed and unsigned element families plus `_n_` scalar forms, all routed through `SVE_ACLE_FUNC` and checked against `llvm.aarch64.sve.ssubwt.*` / `usubwt.*`.
- Integration/risk/study notes: The value of this file is opcode discrimination between `subwb` and `subwt` for the same source-level type shapes. It does not validate lane selection semantically, only that Clang chooses the expected intrinsic and emits scalar splats when required.
