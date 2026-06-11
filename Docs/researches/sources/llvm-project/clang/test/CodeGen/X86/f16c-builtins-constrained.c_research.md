# Research: sources/llvm-project/clang/test/CodeGen/X86/f16c-builtins-constrained.c

Source group: `group-005733-7a1efc6e7e6b`
Grouped report: `Docs/researches/groups/group-005733-7a1efc6e7e6b_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/f16c-builtins-constrained.c`
Verifies strict-FP lowering of F16C conversion builtins under `-ffp-exception-behavior=strict` for C and C++ on x86_64/i386 Darwin with `+f16c`. The important functions are `_cvtsh_ss`, `_cvtss_sh`, `_mm_cvtph_ps`, `_mm256_cvtph_ps`, `_mm_cvtps_ph`, and `_mm256_cvtps_ph`, with checks for constrained `fpext`/`sitofp` intrinsics and normal x86 `vcvtps2ph` intrinsics.

Dependencies are `<immintrin.h>` and LLVM constrained FP intrinsics plus `llvm.x86.vcvtps2ph.{128,256}`; integration role is ensuring Clang preserves strict exception semantics when wrapping hardware half-conversion builtins. Risk is narrow coverage: it checks IR form, not runtime exceptions, rounding diversity, or non-strict modes.
