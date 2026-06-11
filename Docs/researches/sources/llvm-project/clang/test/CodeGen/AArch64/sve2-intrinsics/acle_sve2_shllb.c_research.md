# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_shllb.c

Source group: `group-005155-4f7ab8872fa1`
Grouped report: `Docs/researches/groups/group-005155-4f7ab8872fa1_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_shllb.c`
- Purpose: CodeGen test for SVE2 `svshllb*_n_*` ACLE intrinsics, checking shift-left-long on the lower half maps to `llvm.aarch64.sve.{s,u}shllb.*`.
- Important symbols/config: `SVE_ACLE_FUNC` switches between full and overloaded ACLE spellings; `RUN` lines cover C/C++, normal and `SVE_OVERLOADED_FORMS`, with `+sve +sve2`; `REQUIRES: aarch64-registered-target`.
- Dependencies: `arm_sve.h`, Clang builtin lowering, LLVM IR names such as `sshllb.nxv8i16` / `ushllb.nxv2i64`, and `FileCheck`.
- Integration role: Verifies frontend name resolution and backend intrinsic selection across signed/unsigned widening paths `8->16`, `16->32`, `32->64`.
- Risks: Only immediate edge values are covered (`0/7`, `0/15`, `0/31`); test is structural only and does not validate runtime semantics or illegal immediates.
- Study notes: Compare with `shllt.c`; this file establishes the “bottom/low lanes” lowering pattern and confirms C++ mangled names separately.
