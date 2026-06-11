# Research: sources/llvm-project/clang/lib/Headers/avx512vnniintrin.h

Source group: `group-004930-6a3c53c8b6df`
Grouped report: `Docs/researches/groups/group-004930-6a3c53c8b6df_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vnniintrin.h`
- Purpose: provides full-width 512-bit AVX-512 VNNI intrinsics for dot-product accumulate operations over bytes and words.
- Important symbols/configuration: a single `__DEFAULT_FN_ATTRS` macro targets `avx512vnni` with `__min_vector_width__(512)`. Public APIs include `_mm512_dpbusd_epi32`, `_mm512_dpbusds_epi32`, `_mm512_dpwssd_epi32`, `_mm512_dpwssds_epi32`, plus `mask` and `maskz` variants.
- Dependencies: implemented via `__builtin_ia32_vpdpbusd512`, `vpdpbusds512`, `vpdpwssd512`, `vpdpwssds512`, with post-operation mask blending through `__builtin_ia32_selectd_512`. Uses `_mm512_setzero_si512` for zero-masked behavior.
- Integration role: this is the 512-bit counterpart to the VL VNNI header, providing the canonical intrinsic spellings used by frontend tests and user code when targeting non-VL AVX-512 VNNI.
- Risks: same semantic hazards as the VL header apply, especially byte signedness and saturation behavior. Since masked wrappers preserve `__S` in masked-off lanes, misuse can silently retain stale accumulator data.
- Study notes: compared with the VL version, this file is structurally simpler: no macro-only base intrinsics, no C++ `constexpr`, and only 512-bit `selectd_512` merges.
