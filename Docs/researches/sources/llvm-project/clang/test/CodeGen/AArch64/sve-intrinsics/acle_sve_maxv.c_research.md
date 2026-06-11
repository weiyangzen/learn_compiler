# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_maxv.c

Source group: `group-005134-53a5cc52091e`
Grouped report: `Docs/researches/groups/group-005134-53a5cc52091e_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sve-intrinsics/acle_sve_maxv.c`
- Purpose: CodeGen test for horizontal max reductions `svmaxv_*` across signed integers, unsigned integers, and floating-point types.
- Important symbols/config:
  - Reuses `MODE_ATTR` and `SVE_ACLE_FUNC`.
  - Covers `s8/s16/s32/s64`, `u8/u16/u32/u64`, and `f16/f32/f64`.
- Dependencies:
  - `arm_sve.h`.
  - LLVM reduction intrinsics `smaxv`, `umaxv`, `fmaxv`.
  - Predicate conversion helpers for non-8-bit element widths.
- Integration role: validates Clang’s lowering of vector-to-scalar max reductions, complementing the elementwise `svmax` file.
- Risks:
  - No scalar-second-operand or predication-mode variants here, so coverage is limited to the reduction API surface.
  - Float reduction behavior is plain `fmaxv`, not number-preserving `fmaxnmv`; confusing the two is a likely maintenance error.
- Study notes:
  - Signed and unsigned integer reductions are split to distinct intrinsic families.
  - 8-bit integer reductions use the full `svbool_t` shape directly; wider types require narrowing conversion first.
