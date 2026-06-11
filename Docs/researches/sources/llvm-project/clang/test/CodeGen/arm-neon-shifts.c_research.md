# Research: sources/llvm-project/clang/test/CodeGen/arm-neon-shifts.c

Source group: `group-005746-d929134fa14a`
Grouped report: `Docs/researches/groups/group-005746-d929134fa14a_research.md`

## `sources/llvm-project/clang/test/CodeGen/arm-neon-shifts.c`
- Purpose: Verifies immediate shift-right and shift-right-accumulate intrinsics, especially edge cases at the maximum shift amount.
- Important symbols/config: `test_shift_vshr`, `test_shift_vshr_smax`, `test_shift_vshr_umax`, `test_shift_vsra`, `test_shift_vsra_smax`, `test_shift_vsra_umax`.
- Dependencies: `<arm_neon.h>`; plain LLVM `lshr`, `ashr`, and `add`; FileCheck uses splat shift constants and `zeroinitializer`.
- Integration role: Confirms Clang canonicalizes special cases like unsigned shift by element width to zero, and signed shift by width to arithmetic shift by width-minus-one.
- Risks: Coverage is limited to 8-bit vectors and two instruction families. These are semantic edge cases, so regressions in constant-folding or intrinsic range handling would matter.
- Study notes: The tests encode the Arm intrinsic rule that a shift-by-width immediate is legal at the API level but maps to special IR behavior rather than a literal over-wide shift.
