# Research: sources/llvm-project/clang/lib/Headers/avx10_2bf16intrin.h

Source group: `group-004924-88889dfc07d9`
Grouped report: `Docs/researches/groups/group-004924-88889dfc07d9_research.md`

## `sources/llvm-project/clang/lib/Headers/avx10_2bf16intrin.h`
Purpose: header-only AVX10.2 BF16 intrinsic surface for 128-bit and 256-bit vector operations. It defines BF16 vector aliases, zero/cast/load/store helpers, arithmetic, comparisons, classification, scaling/reciprocal/sqrt-style math, permutes, and fused multiply-add variants.

Important symbols/configuration:
- Gated by `__IMMINTRIN_H` and `__SSE2__`; all wrappers carry `__target__("avx10.2")`.
- Introduces unaligned aliases `__m128bh_u` and `__m256bh_u`.
- Core attribute macros: `__DEFAULT_FN_ATTRS128/256` and `..._CONSTEXPR`.
- Uses Clang builtins extensively: `__builtin_ia32_*`, `__builtin_elementwise_*`, `__builtin_shufflevector`, `__builtin_bit_cast`.

Dependencies/integration:
- Depends on preexisting SIMD types and helpers from `<immintrin.h>` such as `__m128bh`, `__m256bh`, `__m128h`, `__mmask8/16`, `_mm_setzero_ps`, `_mm256_set1_epi32`.
- Acts as the frontend mapping from C/C++ intrinsics to LLVM/Clang x86 builtins for AVX10.2 BF16 codegen.

Risks:
- Semantics rely heavily on exact builtin lowering; many wrappers are pure casts/selects, so ABI/codegen correctness is compiler-sensitive.
- Masked scalar-ish helpers such as `_mm_load_sbh`, `_mm_mask_load_sbh`, `_mm_store_sbh`, `_mm_move_sbh` operate on only lane 0 and may be easy to misuse as full-vector operations.
- Immediate-based macros (`reduce`, `roundscale`, `getmant`, compare/fpclass macros) do not type-check immediates beyond builtin enforcement.

Study notes:
- The file is structured in layers: representation/casts, memory movement, construction, arithmetic, comparisons/classification, transcendental-ish ops, then FMA families.
- BF16 `min/max/scalef/rcp/getexp/rsqrt` use explicit x86 builtins, while simpler ops (`add/sub/mul/div/sqrt/fma`) use generic vector/elementwise builtins.
