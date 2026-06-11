# Research: sources/llvm-project/clang/test/CodeGen/X86/avx10_2satcvt-builtins.c

Source group: `group-005724-6e4ed013df16`
Grouped report: `Docs/researches/groups/group-005724-6e4ed013df16_research.md`

## `sources/llvm-project/clang/test/CodeGen/X86/avx10_2satcvt-builtins.c`
- Purpose: CodeGen coverage for AVX10.2 saturating narrowing conversions to signed/unsigned 8-bit integers from BF16, FP16, and FP32 inputs, including both normal and truncating (`cvtts`) variants.
- Important symbols:
  - BF16: `_mm*_ipcvts_bf16_epi8/epu8`, `_mm*_ipcvtts_bf16_epi8/epu8` -> `vcvtbf16...` / `vcvttbf16...` intrinsics.
  - FP16: `_mm*_ipcvts_ph_epi8/epu8`, `_mm*_ipcvtts_ph_epi8/epu8` -> `vcvtph2ibs/iubs` and `vcvttph2ibs/iubs`.
  - FP32: `_mm*_ipcvts_ps_epi8/epu8`, `_mm*_ipcvtts_ps_epi8/epu8` -> `vcvtps2ibs/iubs` and `vcvttps2ibs/iubs`.
  - Mask and maskz variants are present for all 128/256-bit families.
- Configuration/deps: freestanding AVX10.2 test on `x86_64` and `i386`; depends on `<immintrin.h>`.
- Integration role: validates that the saturating-convert builtin surface in the headers reaches the right LLVM backend hooks for byte-packing conversions.
- Risks: BF16 masked forms often verify `select` explicitly, but many FP16/FP32 masked tests only check the intrinsic call. The file only covers 8-bit destinations and 128/256-bit widths.
- Study notes: backend naming distinguishes ordinary saturating convert (`vcvt*`) from truncating saturating convert (`vcvtt*`), mirroring the x86 `cvt` vs `cvtt` convention.
