# Research: sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_fp8_fdot.c

Source group: `group-005116-d910f0223366`
Grouped report: `Docs/researches/groups/group-005116-d910f0223366_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/sme2-intrinsics/acle_sme2_fp8_fdot.c`
Purpose: checks FP8 dot-product ACLE lowering for ZA16/ZA32 accumulators across lane, single, and multi forms and `vg1x2`/`vg1x4` tuple widths. Key details are FP8-specific types from `<arm_sme.h>`, explicit `fpm_t fpmr` arguments lowered through `llvm.aarch64.set.fpmr`, required features `+sme-f8f16 +sme-f8f32`, and `__arm_inout("za")`; study note is that FPMR programming is part of the ABI contract here, so this file is especially useful for understanding how frontend intrinsics couple data operands with FP8 mode state.
