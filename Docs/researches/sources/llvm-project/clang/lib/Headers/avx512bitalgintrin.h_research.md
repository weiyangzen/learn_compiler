# Research: sources/llvm-project/clang/lib/Headers/avx512bitalgintrin.h

Source group: `group-004925-746a872ae73e`
Grouped report: `Docs/researches/groups/group-004925-746a872ae73e_research.md`

## `sources/llvm-project/clang/lib/Headers/avx512bitalgintrin.h`
Purpose: this header provides a small AVX-512 BITALG intrinsic surface, mainly vector popcount and bit-shuffle-mask operations. It is another `<immintrin.h>`-only public header.

Important symbols/configuration: the single `__DEFAULT_FN_ATTRS` macro sets `__target__("avx512bitalg")`, min vector width 512, and constexpr in C++11+. Exposed intrinsics are `_mm512_popcnt_epi16`, `_mm512_popcnt_epi8`, their mask/maskz forms, and `_mm512_bitshuffle_epi64_mask` / `_mm512_mask_bitshuffle_epi64_mask`.

Dependencies: popcount uses `__builtin_elementwise_popcount`; masked vector forms use `__builtin_ia32_selectw_512` and `__builtin_ia32_selectb_512`; bitshuffle mask uses `__builtin_ia32_vpshufbitqmb512_mask`. It also relies on externally defined AVX-512 types and helpers like `__m512i`, `__mmask32`, `__mmask64`, and `_mm512_setzero_si512`.

Integration role: compared with the larger AVX headers, this file is a narrowly scoped feature header that adds BITALG-specific operations on top of the common AVX-512 type system. It is effectively a thin name-and-mask-semantics adapter over a few compiler primitives.

Risks: mask widths differ by operation (`__mmask32` for 16-bit lanes, `__mmask64` for 8-bit lanes and bitshuffle results), so type mismatches are easy. `_mm512_bitshuffle_epi64_mask` returns a mask, not a data vector, which changes how downstream code must consume it. As with other target-marked headers, accidental use in non-BITALG compilation paths can create target-feature dependencies.

Study notes: this file is useful as a minimal example of Clang intrinsic-header style. It shows the two common implementation patterns clearly: direct lowering to an elementwise builtin for pure per-lane transforms, and explicit select-builtins for merge/zero masking semantics.
