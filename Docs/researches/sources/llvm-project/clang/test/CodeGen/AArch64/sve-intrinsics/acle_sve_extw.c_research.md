# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_extw.c

Source group: `group-005129-b4a01260b88d`
Grouped report: `Docs/researches/groups/group-005129-b4a01260b88d_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_extw.c`
- Purpose: CodeGen coverage for `svextw` ACLE intrinsics on AArch64 SVE/SME, verifying sign/zero extension of 32-bit lanes into 64-bit vectors.
- Important symbols/config: `MODE_ATTR` becomes `__arm_streaming` under `__ARM_FEATURE_SME`; `SVE_ACLE_FUNC` switches between overloaded and non-overloaded naming; RUN lines test C/C++, overloaded forms, IR emission, and assembly acceptance under both `+sve` and `+sme`.
- Dependencies: `<arm_sve.h>`, LLVM intrinsics `llvm.aarch64.sve.sxtw.*`, `llvm.aarch64.sve.uxtw.*`, and predicate narrowing via `llvm.aarch64.sve.convert.from.svbool.*`.
- Integration role: Confirms Clang lowers `_z`, `_m`, `_x` policy variants correctly: zeroing inactive lanes, preserving `inactive`, or using `undef` for inactive lanes.
- Risks: The test is very IR-shape-specific; backend or canonicalization changes in inactive-lane representation or predicate conversion could require check updates without changing semantics.
- Study notes: This file is a clean example of how ACLE policy suffixes map into LLVM IR operand conventions.
