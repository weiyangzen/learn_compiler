# Research: sources/gcc/libstdc++-v3/include/experimental/bits/simd_neon.h

## Purpose
This header supplies ARM NEON-specific SIMD and mask backend implementations for libstdc++'s experimental `simd` ABI. It extends the generic builtin backend with NEON-aware reductions, masked memory operations, math intrinsics, and efficient mask summaries.

## Important APIs and Data Structures
- `_CommonImplNeon` inherits `_CommonImplBuiltin` and currently reuses its store behavior.
- `_SimdImplNeon<_Abi>` is the main backend implementation for NEON ABIs.
  - `_S_masked_load` and `_S_masked_store_nocvt` implement lane-wise masked memory access.
  - `_S_reduce` contains custom horizontal reduction logic using vector permutations and recursive splitting.
  - `_S_sqrt`, `_S_trunc`, `_S_round`, `_S_floor`, and `_S_ceil` map to NEON math intrinsics when available.
- `_MaskImplNeonMixin::_S_to_bits` compresses NEON mask vectors into `_SanitizedBitMask<_Np>` values using pairwise-add idioms.
- `_MaskImplNeon<_Abi>` provides mask predicates and statistics:
  - `_S_all_of`, `_S_any_of`, `_S_none_of`, `_S_some_of`
  - `_S_popcount`
  - `_S_find_first_set`, `_S_find_last_set`

## Control Flow
- The file is only valid when `_GLIBCXX_SIMD_HAVE_NEON` is true; otherwise inclusion is rejected with `#error`.
- Masked load/store operations do not rely on NEON gather/scatter primitives. They iterate over lanes with `__execute_n_times`, applying the mask one element at a time.
- `_S_reduce` prefers specialized NEON paths when evaluation is not constant:
  1. For 16-byte full vectors with at least four lanes, it splits into two 8-byte NEON vectors and recursively reduces.
  2. For exact lane counts 8, 4, and 2, it repeatedly permutes and combines lanes with the provided binary operator.
  3. If none of those apply, it falls back to `_SimdImplBuiltin`.
- Math operations use feature-gated paths:
  - `_S_sqrt` uses AArch64 NEON sqrt intrinsics when `__have_neon_a64` is available.
  - `_S_trunc`, `_S_round`, `_S_floor`, and `_S_ceil` use ARMv8/A32 rounding intrinsics when `__have_neon_a32` is available.
  - `float` truncation has an extra fallback that round-trips through integer conversion for values below `2^23`.
  - Unhandled forms defer to the builtin backend.
- `_MaskImplNeonMixin::_S_to_bits` takes different paths by vector width and element size, building bit selectors and then folding the selected sign/all-ones lanes into a compact mask value with NEON pairwise-add instructions.
- `_MaskImplNeon` mask predicates normalize partial vectors via `_Abi::_S_implicit_mask<_Tp>()` before testing all/any/none/some conditions.

## Dependencies
- Requires C++17 or later.
- Requires NEON support and the broader SIMD support headers that define `_SimdImplBuiltin`, `_MaskImplBuiltin`, `_MaskImplBuiltinMixin`, `_SimdWrapper`, `_VectorTraits`, `simd`, `simd_mask`, `split`, `__vector_permute`, `__to_intrin`, `__vector_bitcast`, and helper traits.
- Uses ARM NEON intrinsics such as `vsqrt*`, `vrnd*`, `vpadd*`, and `vaddv*`, with separate AArch64 and older ARM handling.

## Integration Points
- This file acts as the `_SimdImpl` and `_MaskImpl` backend for NEON ABI tags used elsewhere in the SIMD library.
- `simd_math.h` forwards math functions like `sqrt`, `trunc`, `floor`, `ceil`, and mask/classification helpers into these `_S_*` implementations when a NEON ABI is active.
- Generic library code relies on `_S_to_bits`, `_S_popcount`, and first/last-set queries to implement mask algorithms efficiently on NEON vectors.
- The fallback path to `_SimdImplBuiltin` and `_MaskImplBuiltin` keeps NEON integrated with the common backend contract instead of fully replacing it.

## Risks
- The implementation is highly dependent on subtle differences between AArch64 and earlier ARM NEON revisions; mistakes in feature gating can silently select an incorrect or slower path.
- Mask compression logic is hand-crafted by lane width and vector width, so off-by-one or partial-vector bugs would affect `all_of`, `any_of`, and popcount-derived behavior.
- Several operations are still lane-wise loops rather than native vector masked instructions, which may preserve correctness but can hide performance cliffs.
- `_S_reduce` assumes certain vector sizes and full-vector properties; partial ABI mismatches would change which path is used.

## Test/Build Signals
- Hard compile-time gate: `#if !_GLIBCXX_SIMD_HAVE_NEON` emits an error.
- Feature flags `__have_neon_a64` and `__have_neon_a32` control whether true hardware math intrinsics are used.
- `_S_reduce` branches on `__builtin_is_constant_evaluated()`, so constexpr and runtime testing may exercise different implementations.
- The presence of both aarch64-specific and non-aarch64 code paths in `_S_to_bits` indicates that cross-target build coverage is important for this header.
