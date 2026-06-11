# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2satcvtds-builtins.c

Source group: `group-005724-6e4ed013df16`
Grouped report: `Docs/researches/groups/group-005724-6e4ed013df16_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2satcvtds-builtins.c`
- Purpose: baseline AVX10.2 truncating saturating conversion coverage for 128-bit and 256-bit FP32/FP64 inputs to signed/unsigned 32-bit integer vectors.
- Important symbols: `_mm/_mm256_cvtts_pd_epi32/epu32`, `_mm/_mm256_cvtts_ps_epi32/epu32`, plus `_mask` and `_maskz` variants. Checked intrinsics are `@llvm.x86.avx10.mask.vcvttpd2dqs/udqs.{128,256}` and `@llvm.x86.avx10.mask.vcvttps2dqs/udqs.{128,256}`.
- Configuration/deps: freestanding AVX10.2 test for both `i386` and `x86_64`; depends on `<immintrin.h>` and `<stddef.h>`.
- Integration role: serves as the non-512, non-x64-specialized core test for the AVX10.2 truncating saturating convert-to-dword family, complementing the separate 512-bit and x64-only files.
- Risks: no explicit-rounding forms here, and most masked cases only check that Clang selects the right intrinsic rather than validating merge/zero-mask IR structure.
- Study notes: result type tracks final packed lane width rather than source width: FP64 256-bit conversions still return `__m128i` because four doubles become four 32-bit integers.
