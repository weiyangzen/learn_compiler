# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vaeskf1-out-of-range.c

Source group: `group-005707-a5e7af484d53`
Grouped report: `Docs/researches/groups/group-005707-a5e7af484d53_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vaeskf1-out-of-range.c`
Purpose: negative tests for AES key-schedule intrinsic immediate bounds. It checks that `vaeskf1` rejects a round/key immediate outside the valid encoded range.

Important symbols/configuration: the tested APIs are `__riscv_vaeskf1_vi_u32m1` and `_tu`, using illegal immediate `33` with expected valid range `[0, 31]`. Feature gating includes `+zvkned` and `+experimental` in addition to RVV and FP flags.

Dependencies/integration role: this validates newer crypto RVV intrinsic metadata in the frontend. It is important because these crypto intrinsics depend on extension-specific gating beyond baseline RVV.

Risks/study notes: the visible file only covers unmasked and `_tu` forms. It is a narrow semantic check, but a good signal for extension-specific immediate validators.
