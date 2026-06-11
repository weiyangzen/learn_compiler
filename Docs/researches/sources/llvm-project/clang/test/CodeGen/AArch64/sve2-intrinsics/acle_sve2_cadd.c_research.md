# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cadd.c

Source group: `group-005147-bb29560afda3`
Grouped report: `Docs/researches/groups/group-005147-bb29560afda3_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_cadd.c`
Purpose: tests complex add intrinsics `svcadd` for all integer lane sizes and both allowed rotations used by the ACLE wrappers here (`90`, `270`). Important symbols/configuration: `SVE_ACLE_FUNC` plus `+sve2`; each function hardcodes an immediate rotation, so the IR check verifies constant folding into the intrinsic operand. Dependencies/integration: lowers to `llvm.aarch64.sve.cadd.x.*`, with element width driving the vector type. Risks/study notes: immediate legality is the sensitive part; this file documents that Clang should pass rotation constants straight through and preserve exact C/C++ manglings for each typed wrapper.
