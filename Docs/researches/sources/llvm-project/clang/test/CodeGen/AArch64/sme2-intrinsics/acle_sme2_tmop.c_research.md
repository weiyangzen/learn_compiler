# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_tmop.c

Source group: `group-005119-10c5050d2673`
Grouped report: `Docs/researches/groups/group-005119-10c5050d2673_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_tmop.c`
Purpose: tests tensor-multiply outer-product lane intrinsics (`svtmopa_lane_*`) across signed, unsigned, floating, bfloat16, and mfloat8 cases.

Important symbols/config:
- Requires `+sme-tmop` plus several extension flags: `+sme-f16f16 +sme-f8f32 +sme-b16b16 +sme-f8f16 +sme +sme2`.
- Uses `SME_ACLE_FUNC` instead of the SVE-style macro.
- All wrappers are `__arm_streaming __arm_inout("za")`.
- Visible intrinsic families include `stmopa`, `utmopa`, `sutmopa`, `ustmopa`, and `ftmopa`.
- Lane arguments are compile-time immediates (`1` for slice selector, `3` for lane).
- `*_fpm` mfloat8 forms first emit `@llvm.aarch64.set.fpmr`.

Dependencies/integration role:
- Verifies frontend selection among signed/unsigned/mixed/floating TMOP variants and the extra FPMR setup path for mfloat8.
- Bridges ACLE surface to LLVM SME TMOP intrinsics with explicit ZA side effects.

Risks/study notes:
- The mfloat8 cases are the most ABI/tooling-sensitive because they involve both packed `i8` vectors and FPMR state.
- Only fixed lane values are tested, so immediate-range validation is outside this file.
