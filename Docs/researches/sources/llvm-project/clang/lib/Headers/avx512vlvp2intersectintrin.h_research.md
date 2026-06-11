# Research: sources/llvm-project/clang/lib/Headers/avx512vlvp2intersectintrin.h

Source group: `group-004930-6a3c53c8b6df`
Grouped report: `Docs/researches/groups/group-004930-6a3c53c8b6df_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512vlvp2intersectintrin.h`
- Purpose: exposes 128-bit and 256-bit AVX-512 VL VP2INTERSECT intrinsics, which compute cross-vector equality indicators and write results into two mask outputs.
- Important symbols/configuration: `__DEFAULT_FN_ATTRS128`/`256` target `avx512vl,avx512vp2intersect`; the public entry points are `_mm256_2intersect_epi32`, `_mm256_2intersect_epi64`, `_mm_2intersect_epi32`, `_mm_2intersect_epi64`.
- Dependencies: each wrapper is a thin call to `__builtin_ia32_vp2intersect_d_*` or `_q_*`, passing vector operands and pointers to output masks. It also depends on `__mmask8*` storage for all VL forms shown here.
- Integration role: unlike typical value-returning intrinsics, these wrappers model instructions that materialize results through mask-register outputs, so the header defines the C ABI surface with pointer arguments rather than vector return types.
- Risks: callers must provide valid writable mask pointers; there is no null or aliasing protection in the wrapper. The comments say “even/odd pair of mask registers,” but at C level the interface is just two output pointers, so the hardware register pairing is abstracted away.
- Study notes: the 32-bit and 64-bit forms differ only in vector element interpretation and builtin name suffix (`d` vs `q`). This file is pure wrapper glue with no masking combinators or constexpr behavior.
