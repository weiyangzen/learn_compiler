# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sbclb.c

Source group: `group-005154-4c4d98dffb90`
Grouped report: `Docs/researches/groups/group-005154-4c4d98dffb90_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sbclb.c`
- Purpose: Verifies unsigned subtract-with-carry long bottom-half intrinsics `svsbclb` for 32-bit and 64-bit lanes, including scalar third-operand helpers.
- Important symbols/config: standard `SVE_ACLE_FUNC` dispatch and SVE2 codegen `RUN` lines; only unsigned APIs are visible in this file.
- Lowering details: vector forms call `llvm.aarch64.sve.sbclb.nxv4i32` or `.nxv2i64`; `_n_` forms splat scalar carry/subtrahend operands with `insertelement` and `shufflevector`.
- Dependencies/integration role: these are multiword arithmetic building-block tests, confirming that Clang exposes the SVE2 carry-chain primitive with correct operand order and scalar broadcast handling.
- Risks/study notes: coverage is narrow by design, with no predication and no signed variants shown; correctness of carry propagation is only implied by intrinsic choice, not executed.
