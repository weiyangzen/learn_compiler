# Research: sources/gcc/libstdc++-v3/include/bits/simd_mask.h

## Purpose
This header implements the C++26 `<simd>` mask type layer for libstdc++. It provides `std::simd::basic_mask`, mask reshaping helpers such as `rebind`, `resize`, `permute`, `chunk`, and `cat`, and the internal storage/reduction hooks that higher-level mask reductions and vector conditionals rely on.

## Important APIs/data structures
- `rebind`, `rebind_t`, `resize`, and `resize_t` preserve ABI traits while changing element type or lane count.
- `zero_element` and `uninit_element` are sentinel indices used by static permutation logic.
- `permute`, `chunk`, and `cat` are public composition helpers that delegate to per-mask `_S_static_permute`, `_M_chunk`, and `_S_concat`.
- `_SwapNeighbors` and `__bitset_split` are compile-time utilities used to rearrange lanes and split bitsets during recursive construction.
- `basic_mask<_Bytes, _Ap>` has two main implementations:
  - `_Ap::_S_nreg == 1`: single-storage mask with `_M_data`, optional bitmask representation, `_S_implicit_mask`, and direct conversions to/from bitset or integer masks.
  - `_Ap::_S_nreg > 1`: recursive composite mask split into `_M_data0` and `_M_data1`, with `_N0`/`_N1` halves derived from the ABI.
- Internal mask methods that other headers call directly include `_M_all_of`, `_M_any_of`, `_M_none_of`, `_M_reduce_count`, `_M_reduce_min_index`, `_M_reduce_max_index`, `_M_to_uint`, `to_bitset`, and `to_ullong`.
- `__select_impl` is the core conditional-selection primitive for mask-to-mask and mask-to-vector selection.

## Control flow
- Public shape-changing APIs (`permute`, `chunk`, `cat`) are thin wrappers that immediately dispatch into type-specific static helpers on `basic_mask`.
- Construction flow depends on representation:
  - Scalar masks store a `bool`.
  - Bitmask ABIs compress lanes into integer bitfields.
  - Vector-mask ABIs store signed vector lanes where true is represented as all-bits-set.
- Conversion constructors first handle scalar/bool cases, then bitmask/vector-mask conversions, then fall back to x86-specific helpers or generic `__vec_mask_cast`.
- Recursive masks forward most work to low/high submasks. For concatenation, indexing, and conversions they split at `_N0`, recurse, then recombine.
- Reduction predicates branch by storage kind:
  - Scalar: inspect the stored `bool`.
  - Bitmask: compare masked integer bits against `_S_implicit_mask`.
  - x86 runtime vector-mask: call `__x86_vecmask_all/any/none` when the value is not compile-time constant.
  - Generic vector-mask: fall back to `_VecOps`.
- Count/min/max index reductions convert the mask to an integer bit pattern and then use builtins such as `__builtin_popcount`, `__countr_zero`, and `__highest_bit`. Large recursive masks recurse into low/high halves when they exceed `unsigned long long` capacity.

## Dependencies
- Includes `simd_iterator.h` for iterator exposure and `vec_ops.h` for generic vector operations.
- Includes `simd_x86.h` on x86 targets for optimized vector-mask tests and conversion helpers.
- Uses `<bit>` and `<bitset>` for `bit_ceil`, `has_single_bit`, `bitset`, `countr_zero`, and related bit utilities.
- Relies on many internal contracts from surrounding `<simd>` machinery: ABI tags, `__extract_simd_at`, `__vec_mask_cast`, `_IotaArray`, `_Bitmask`, `_ArchTraits`, and precondition helpers.

## Integration points
- `simd_mask_reductions.h` is a thin public wrapper around `_M_all_of`, `_M_any_of`, `_M_none_of`, `_M_reduce_count`, `_M_reduce_min_index`, and `_M_reduce_max_index` defined here.
- `simd_vec.h` depends on this header for `basic_vec::mask_type`, selection via `__select_impl`, conversions between masks and vectors, and chunk/concat utilities shared by vectors.
- `simd_x86.h` provides fast paths that this file conditionally uses for vector-mask tests and some representation conversions, especially byte/short mask rewrites.
- The recursive mask layout is designed to preserve contiguous element ordering so vector code and aliasing-based subscripting can treat multi-register masks as flattened data.

## Risks
- Correctness depends on subtle representation invariants: scalar bools, compressed bitmasks, and signed vector masks must all behave identically at the API boundary.
- Partial-width masks are especially delicate; `_S_implicit_mask` sanitization and the PR120925 workarounds exist to avoid leaking padding bits into predicate results.
- Recursive bit-casts and aliasing-based element access are layout-sensitive and assume ABI-specific packing and alignment rules stay consistent.
- Several paths have x86-only optimization branches and generic fallbacks; feature-detection mismatches or backend codegen regressions could change semantics or performance.
- `to_ullong` has an explicit precondition for large masks with set bits outside the representable range.

## Test/build signals
- Entire header is gated by `#if __cplusplus >= 202400L`, so it only participates in C++26 `<simd>` builds.
- It is an internal libstdc++ header, not intended for direct inclusion; successful integration depends on the surrounding `<simd>` internal type traits and ABI framework.
- There are compile-time `static_assert`s validating `__bitset_split`, ABI compatibility during `resize`, contiguity/padding assumptions for recursive masks, and representation limits such as concatenation to at most 64 bits for some paths.
- The code contains named issue references and bug workarounds (`LWG` notes, PR120925), which are useful indicators for regression testing around partial masks, conversions, and concatenation.
