# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_faminmax.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_faminmax.c`
Purpose: verifies ACLE wrappers for SME2 `svamax`/`svamin` on multi-vector float tuples (`x2`, `x4`) and checks that they lower to `llvm.aarch64.sme.famax.*` and `famin.*` intrinsics for f16/f32/f64. Dependencies are `<arm_sme.h>`, `+sme +sme2 +faminmax`, and the short overloaded-form macro; integration-wise this is a direct frontend-to-IR mapping test, and the main study note is that it exercises tuple coercion heavily but does not test diagnostics, lane variants, or non-floating types.
