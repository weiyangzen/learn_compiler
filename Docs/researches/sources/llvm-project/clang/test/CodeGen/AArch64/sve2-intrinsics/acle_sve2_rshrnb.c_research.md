# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rshrnb.c

Source group: `group-005154-4c4d98dffb90`
Grouped report: `Docs/researches/groups/group-005154-4c4d98dffb90_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_rshrnb.c`
- Purpose: Tests non-predicated narrowing bottom-half rounding shift-right intrinsics `svrshrnb` for signed and unsigned widened inputs.
- Important symbols/config: uses the same overloaded/full-name macro harness; each width has two immediates, `1` and the destination bit width (`8/16/32`), to validate endpoint lowering.
- Lowering details: calls `llvm.aarch64.sve.rshrnb.*` with source types `nxv8i16`, `nxv4i32`, or `nxv2i64`, returning narrower doubled-lane vectors (`svint8_t`, `svint16_t`, `svint32_t` and unsigned analogs).
- Dependencies/integration role: this is a pure builtin-lowering check for SVE2 narrowing arithmetic, separate from predication concerns and separate from the “top” merge form tested elsewhere.
- Risks/study notes: signed and unsigned source APIs both lower to the same intrinsic spelling in visible IR, so type correctness is carried by operand types; no predicate, diagnostics, or assembly-level packing behavior is tested here.
