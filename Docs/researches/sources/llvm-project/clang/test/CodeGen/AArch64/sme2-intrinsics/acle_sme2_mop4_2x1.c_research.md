# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mop4_2x1.c

Source group: `group-005118-f8a01338b748`
Grouped report: `Docs/researches/groups/group-005118-f8a01338b748_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_mop4_2x1.c`
- Purpose: covers MOP4 `2x1` lowering, the shape dual of `1x2`, where `zn` is an `x2` aggregate and `zm` is a single vector.
- Important symbols/config: only C RUN lines are present; there is no C++ check coverage in this file. It still uses `SME_ACLE_FUNC` and `SME_OVERLOADED_FORMS`, with immediate selector `1`.
- Dependencies: `<arm_sme.h>` and `.2x1` LLVM intrinsics across integer, mixed-sign, `f16`, `bf16`, `f32`, and `f64` families.
- Integration role: ensures aggregate lhs ABI lowering to `ZN_COERCE0/1` and correct intrinsic family selection for each type combination.
- Risks: there is a visible copy/paste bug: `test_svmop4s_2x1_za32_u16_u16` calls `SME_ACLE_FUNC(svmop4a,...)` even though its CHECK expects `umop4s`. This file also lacks the C++ validation present in sibling MOP4 tests.
- Study notes: if debugging MOP4 shape issues, compare this file with `mop4_1x2.c`; the expected IR is nearly identical except that the coerced aggregate moves from `zm` to `zn`.
