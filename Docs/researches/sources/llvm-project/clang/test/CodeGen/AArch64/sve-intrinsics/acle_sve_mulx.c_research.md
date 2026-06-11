# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_mulx.c

Source group: `group-005137-68a54b961c49`
Grouped report: `Docs/researches/groups/group-005137-68a54b961c49_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_mulx.c`
- Purpose: CodeGen regression test for ACLE `svmulx*` floating-point multiply-extended intrinsics on AArch64 SVE, including vector-vector and vector-scalar forms.
- Important symbols/config: `MODE_ATTR` adds `__arm_streaming` under SME; `SVE_ACLE_FUNC` switches between overloaded and non-overloaded ACLE spellings; `RUN` lines cover C/C++, normal/overloaded forms, IR checking, and assembly-only acceptance under both `+sve` and `+sme`.
- Dependencies: `<arm_sve.h>` types and builtins; LLVM IR intrinsics such as `llvm.aarch64.sve.fmulx.*`, `llvm.aarch64.sve.fmulx.u.*`, and `llvm.aarch64.sve.convert.from.svbool.*`; `opt` and `FileCheck`.
- Integration role: Verifies Clang lowers `_z`, `_m`, `_x` and `_n_` variants for `f16/f32/f64` correctly, including predicate narrowing from `svbool_t` to lane-size masks and scalar splatting for `_n_` forms.
- Risks: The `_x` forms intentionally check `.u` intrinsics and leave inactive lanes unspecified, so backend lowering changes can break checks even if semantics stay valid; `_z` forms rely on explicit zeroing via `select`; scalar broadcast patterns (`insertelement` + `shufflevector`) are brittle against IR canonicalization.
- Study notes: This file is a good map of SVE predication modes: `_z` zeroes inactive lanes before `fmulx`, `_m` merges with the first operand, `_x` uses unspecified inactive lanes, and `_n_` variants expose how scalar ACLE arguments become vector splats in IR.
