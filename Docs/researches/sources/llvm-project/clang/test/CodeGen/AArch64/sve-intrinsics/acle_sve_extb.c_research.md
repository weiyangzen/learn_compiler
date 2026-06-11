# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_extb.c

Source group: `group-005128-5129a7f6cb7c`
Grouped report: `Docs/researches/groups/group-005128-5129a7f6cb7c_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_extb.c`
- Purpose: codegen coverage for byte-extension builtins `svextb_*`, both signed (`sxtb`) and unsigned (`uxtb`), under `_z/_m/_x` predication.
- Important symbols/config: standard `MODE_ATTR`/`SVE_ACLE_FUNC` setup; only widening destinations are covered here (`s16/s32/s64` and `u16/u32/u64`), matching byte-to-larger-element extension semantics.
- Dependencies: `arm_sve.h`; LLVM intrinsics `llvm.aarch64.sve.sxtb.*` and `llvm.aarch64.sve.uxtb.*`; mask narrowing uses `convert.from.svbool.*`.
- Integration role: verifies the inactive-lane policy is encoded through the first intrinsic operand: `zeroinitializer` for `_z`, passthrough `inactive` for `_m`, and `undef` for `_x`.
- Risks: this family is sensitive to signedness mistakes and wrong inactive-lane semantics; because the op/result type is the same scalable vector type in IR, the semantic “extend low byte of each lane” behavior depends entirely on selecting the correct intrinsic.
- Study notes: this file is a clean example of the common masked-widening pattern used throughout SVE lowering.
