# Research: sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfrec7-out-of-range.c

Source group: `group-005708-0a4de85fed5f`
Grouped report: `Docs/researches/groups/group-005708-0a4de85fed5f_research.md`

## `sources/llvm-project/clang/test/CodeGen/RISCV/rvv-intrinsics-handcrafted/vfrec7-out-of-range.c`
Purpose: negative semantic test for invalid rounding-mode immediates on reciprocal-estimate `vfrec7` intrinsics. Important symbols/config: `__riscv_vfrec7_v_f32m1_rm` with `_m`, `_tu`, `_tum`, `_tumu`, `_mu`; target enables FP, vector, and half-precision vector support. Dependencies/integration: confirms `<riscv_vector.h>` builtin declarations propagate RM constraints into Clang diagnostics. Risks/study notes: tests only one vector type and one invalid literal, so it is a regression net for declaration generation rather than full semantic coverage.
