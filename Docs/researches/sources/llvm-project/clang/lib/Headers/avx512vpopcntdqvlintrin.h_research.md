# Research: sources/llvm-project/clang/lib/Headers/avx512vpopcntdqvlintrin.h

Source group: `group-004930-6a3c53c8b6df`
Grouped report: `Docs/researches/groups/group-004930-6a3c53c8b6df_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vpopcntdqvlintrin.h`
- Purpose: provides 128-bit and 256-bit VL forms of AVX-512 VPOPCNTDQ intrinsics for lane-wise popcount on 32-bit and 64-bit elements.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS128`/`256` target `avx512vpopcntdq,avx512vl`, with optional `constexpr` in C++11+. APIs include `_mm_popcnt_epi64`, `_mm_popcnt_epi32`, `_mm256_popcnt_epi64`, `_mm256_popcnt_epi32`, plus masked forms.
- Dependencies: core computation again uses `__builtin_elementwise_popcount`, while masking uses `__builtin_ia32_selectq_128/256` and `selectd_128/256`; zero-masked wrappers reuse masked variants with `_mm_setzero_si128` or `_mm256_setzero_si256`.
- Integration role: extends the full-width VPOPCNTDQ interface down to VL sizes while keeping the same naming and merge conventions as the rest of the AVX-512 header family.
- Risks: mask widths are uniform by destination lane count, not by source integer bit width alone, so `_mm_mask_popcnt_epi32` still uses `__mmask8` for 128-bit vectors. That is correct but easy to confuse if reading only the element type.
- Study notes: the structure mirrors `avx512vpopcntdqintrin.h` closely, making it easy to diff 512-bit and VL support. The file has no raw x86 popcount builtin calls; all target specificity is in attributes and merge builtins.
