# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2satcvtds-builtins-x64.c

Source group: `group-005724-6e4ed013df16`
Grouped report: `Docs/researches/groups/group-005724-6e4ed013df16_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2satcvtds-builtins-x64.c`
- Purpose: x86_64-only coverage for truncating saturating “ds” conversions that either return scalar C integers or produce 64-bit integer vectors not available in the 32-bit ABI.
- Important symbols:
  - Scalar: `_mm_cvtts_roundsd_i32/si32/u32`, `_mm_cvtts_roundss_i32/si32/u32` -> `@llvm.x86.avx10.vcvttsd2sis`, `...vcvttsd2usis`, `...vcvttss2sis`, `...vcvttss2usis`.
  - Vector 64-bit outputs: `_mm/_mm256_cvtts_pd_epi64/epu64`, `_mm/_mm256_cvtts_ps_epi64/epu64`, plus `_mask` and `_maskz` forms -> `vcvttpd2qqs/uqqs` and `vcvttps2qqs/uqqs`.
- Dependencies/config: only `x86_64-unknown-unknown`, `<immintrin.h>`, `<stddef.h>`, AVX10.2 enabled.
- Integration role: complements the 32-bit-safe files by checking the part of the API surface that depends on 64-bit targets and wider integer result lanes.
- Risks: tests mainly ensure the intrinsic names are right; they do not distinguish semantic subtleties between `_i32` and `_si32` wrappers beyond identical lowering. No 512-bit 64-bit-destination coverage appears here.
- Study notes: some 256-bit result forms consume only `__m128` input because four 32-bit FP lanes become four 64-bit integers, filling `__m256i`.
