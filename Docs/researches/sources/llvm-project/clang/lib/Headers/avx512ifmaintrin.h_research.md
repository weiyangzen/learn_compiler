# Research: sources/llvm-project/clang/lib/Headers/avx512ifmaintrin.h

Source group: `group-004927-167153496da5`
Grouped report: `Docs/researches/groups/group-004927-167153496da5_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512ifmaintrin.h`
- Purpose: exposes 512-bit AVX-512 IFMA integer fused multiply-add intrinsics on 52-bit limbs inside 64-bit lanes.
- Important symbols/config: `__DEFAULT_FN_ATTRS` targets `avx512ifma` at 512-bit width; defines `_mm512_madd52hi_epu64` and `_mm512_madd52lo_epu64` plus merge/zero masked variants.
- Dependencies: built on `__builtin_ia32_vpmadd52huq512`, `__builtin_ia32_vpmadd52luq512`, and `__builtin_ia32_selectq_512`; needs `__m512i`, `__mmask8`, and zero helpers from umbrella headers.
- Integration role: thin wrapper layer for big-integer / crypto-style multi-precision arithmetic where 52-bit partial products are accumulated into 64-bit lanes.
- Risks: semantics are unsigned and limb-oriented, not general 64-bit multiply-add; mask width is only 8 because operations are per-`u64` lane; callers must understand high-vs-low 52-bit accumulation.
- Study notes: this header is intentionally tiny; most value is in understanding the instruction semantics rather than wrapper complexity.
