# Research: sources/llvm-project/clang/test/CodeGen/AArch64/neon-fp8-intrinsics/acle_neon_fscale.c

Source group: `group-005107-9f492692867f`
Grouped report: `Docs/researches/groups/group-005107-9f492692867f_research.md`

## `sources/llvm-project/clang/test/CodeGen/AArch64/neon-fp8-intrinsics/acle_neon_fscale.c`
Purpose: validates FP8-related `vscale*` intrinsics that scale floating values by integer exponents for f16/f32/f64 vector widths. Important symbols are `test_vscale_f16`, `test_vscaleq_f16`, `test_vscale_f32`, `test_vscaleq_f32`, and `test_vscale_f64`; checks expect direct calls to `llvm.aarch64.neon.fp8.fscale.*` under `+neon +fp8 -O3`. Dependencies are `arm_neon.h`, AArch64 target registration, and compile-only assembly emission alongside IR checking. Integration role: feature-extension coverage for a very new intrinsic family whose semantics are preserved in target-specific LLVM intrinsics. Risks/study notes: `test_vscale_f64` calls `vscaleq_f64`, which matches its `<2 x double>` signature but creates a naming asymmetry worth noticing when reviewing failures; otherwise the file is straightforward and low-risk.
