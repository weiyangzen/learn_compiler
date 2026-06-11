# Research: sources/llvm-project/clang/lib/Headers/movrs_avx10_2_512intrin.h

Source group: `group-004937-4038a1dafe65`
Grouped report: `Docs/researches/groups/group-004937-4038a1dafe65_research.md`

## `sources/llvm-project/clang/lib/Headers/movrs_avx10_2_512intrin.h`
AVX10.2 512-bit MOVRS load intrinsics for x86_64 under `<immintrin.h>`. It defines a 512-bit default attribute with target `"movrs, avx10.2"` and provides `_mm512_loadrs_epi8/16/32/64` plus masked and mask-zero variants using `__builtin_ia32_vmovrs*512` and `__builtin_ia32_select*_*` composition. Integration role is EVEX-style vector API exposure matching standard Intel intrinsic naming conventions. Risks are hard x86_64 gating, dependence on other AVX-512 utility intrinsics like `_mm512_setzero_si512`, and the fact that masking behavior is synthesized by select builtins rather than a single load builtin.
