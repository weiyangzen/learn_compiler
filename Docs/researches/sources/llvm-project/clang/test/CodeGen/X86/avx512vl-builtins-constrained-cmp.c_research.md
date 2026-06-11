# Research: sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins-constrained-cmp.c

Source group: `group-005728-feb3b24f3f9e`
Grouped report: `Docs/researches/groups/group-005728-feb3b24f3f9e_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx512vl-builtins-constrained-cmp.c`
- Purpose: strict-FP CodeGen test for AVX-512VL compare-mask intrinsics over `__m256/__m256d/__m128/__m128d`.
- Configuration: single run with `+avx512f +avx512vl` and `-ffp-exception-behavior=strict`.
- Important symbols: exhaustive wrappers for `_mm{,256}_cmp_ps_mask`, `_mask_cmp_ps_mask`, `_cmp_pd_mask`, `_mask_cmp_pd_mask`, across all `_CMP_*` predicate constants from `0` to `31`. `CHECK` lines verify the immediate predicate passed into `@llvm.x86.avx512.mask.cmp.ps.{128,256}` and `...cmp.pd.{128,256}`.
- Dependencies: only `<immintrin.h>`.
- Integration role: verifies that even in strict floating-point mode, these header intrinsics lower to x86 compare-mask intrinsics with the correct predicate encoding, rather than drifting to different IR forms or mis-encoding the immediate.
- Risks: this is exhaustive in predicate count but shallow in behavior: it checks immediate mapping, not runtime compare semantics. The file is repetitive, so accidental copy/paste mistakes are the main maintenance hazard.
- Study notes: use this as a predicate-to-immediate lookup table. The key distinction is `ps` vs `pd` and 128 vs 256 widths; the mask parameter is simply threaded through to the LLVM intrinsic.
