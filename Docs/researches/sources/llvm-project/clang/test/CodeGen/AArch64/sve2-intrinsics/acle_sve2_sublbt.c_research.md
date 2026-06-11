# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sublbt.c

Source group: `group-005156-e4d3e04e2c6b`
Grouped report: `Docs/researches/groups/group-005156-e4d3e04e2c6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve2-intrinsics/acle_sve2_sublbt.c`
- Purpose/config: CodeGen test for `svsublbt` signed widening subtract intrinsics, built under AArch64 with `+sve +sve2`, `-fclang-abi-compat=latest`, and both normal vs `SVE_OVERLOADED_FORMS`, plus C and C++ name mangling checks.
- Important symbols/deps: `SVE_ACLE_FUNC` abstracts overloaded/non-overloaded spellings from `<arm_sve.h>`; functions cover `svsublbt_s16/s32/s64` and scalar-broadcast `_n_` forms. `FileCheck` expects direct lowering to `llvm.aarch64.sve.ssublbt.*`.
- Integration/risk/study notes: This is a header-to-IR contract test for Clang’s ACLE lowering, not runtime behavior. Coverage is signed-only and unpredicated; scalar forms mainly verify splat generation (`insertelement` + `shufflevector`) before the intrinsic call.
