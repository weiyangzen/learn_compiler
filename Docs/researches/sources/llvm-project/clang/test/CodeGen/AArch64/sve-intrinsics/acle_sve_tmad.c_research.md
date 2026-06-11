# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_tmad.c

Source group: `group-005143-727bbe61babf`
Grouped report: `Docs/researches/groups/group-005143-727bbe61babf_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_tmad.c`
- Purpose: tests floating-point `svtmad` lowering for f16/f32/f64 with immediate control values.
- Important symbols/config: only `SVE_ACLE_FUNC` is present; no SME attribute here. Functions use constant immediate `0`, with an extra f16 case using immediate `7`.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.ftmad.x.*`.
- Integration role: verifies Clang emits the `.x` form of `ftmad` and passes the immediate operand through as a constant integer in IR.
- Risks: immediate-space coverage is minimal; only one nonzero value is checked, and only for f16. The file validates encoding/lowering, not numerical semantics.
- Study notes: all forms are unpredicated and return directly from the intrinsic call. The extra `test_svtmad_f16_1` exists mainly to prove nonzero immediates survive lowering.
