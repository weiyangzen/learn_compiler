# Research: sources/llvm-project/clang/lib/Headers/vaesintrin.h

Source group: `group-004941-b544f7ca3391`
Grouped report: `Docs/researches/groups/group-004941-b544f7ca3391_research.md`

## `sources/llvm-project/clang/lib/Headers/vaesintrin.h`
Defines vector AES intrinsics for AVX/VAES, only through `<immintrin.h>`. Important configuration is separate attribute sets for YMM (`vaes`, 256-bit min width) and ZMM (`avx512f,vaes`, 512-bit min width), with wrappers for `aesenc/aesdec/aesenclast/aesdeclast` on `__m256i` and conditionally `__m512i`; integration role is exposing lane-parallel AES round instructions via Clang builtins. Risks/study notes: 512-bit forms exist only if `__AVX512FINTRIN_H` is already in play, and these APIs are pure round transforms, not full cipher modes or key schedule helpers.
