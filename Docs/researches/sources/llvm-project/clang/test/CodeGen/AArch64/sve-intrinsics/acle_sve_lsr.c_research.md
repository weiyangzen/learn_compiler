# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_lsr.c

Source group: `group-005133-7ba6d8dbb841`
Grouped report: `Docs/researches/groups/group-005133-7ba6d8dbb841_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_lsr.c`
- Purpose: CodeGen regression test for SVE logical shift-right intrinsics, mirroring the `lsl` coverage but only for unsigned data paths and wide/scalar-wide variants.
- Important symbols/configuration: Same `MODE_ATTR`, `SVE_ACLE_FUNC`, `SVE_OVERLOADED_FORMS`, and `-fclang-abi-compat=latest` scaffolding; functions cover `svlsr_*`, `svlsr_wide_*`, and `svlsr_wide_n_*` for `_z`, `_m`, `_x`.
- Dependencies: `<arm_sve.h>`; LLVM intrinsics `llvm.aarch64.sve.lsr.*`, `llvm.aarch64.sve.lsr.u.*`, `llvm.aarch64.sve.lsr.wide.*`, and predicate conversion intrinsics; `FileCheck`.
- Integration role: Ensures unsigned logical right shifts are lowered with the correct inactive-lane handling and correct wide-count operand typing. Scalar shift counts are explicitly splatted into scalable vectors before calling the wide intrinsic.
- Risks: Coverage is intentionally unsigned-only in the visible file, so signed/arithmetic-right-shift behavior is not exercised here; `_x` again depends on distinct intrinsic spellings; predicate conversion mistakes would only show up on narrower element widths.
- Study notes: Compare directly with `acle_sve_lsl.c` to understand the small but important differences between left/right shift lowering and intrinsic naming while the policy machinery stays constant.
