# Research: sources/gcc/libstdc++-v3/include/experimental/bits/simd_builtin.h

## Purpose
This header is the low-level implementation layer for libstdc++'s experimental SIMD ABI backends. It defines the generic vector helpers that ABI traits and backend-specific implementations reuse to build `simd` and `simd_mask` operations, especially for builtin-vector storage, lane permutation, lane extraction, element conversion, loads/stores, and mask materialization.

## Important APIs/Data Structures
- Constant vector helpers `_S_allbits`, `_S_signmask`, and `_S_absmask` provide reusable all-ones/sign/absolute-value masks for vector types.
- Structural vector operations `__vector_permute`, `__vector_shuffle`, `__make_wrapper`, `__wrapper_bitcast`, and `__extract_part` reshape or reinterpret vectors and `_SimdWrapper` payloads without going through public `simd` APIs.
- Conversion helpers `__vector_convert`, `__convert`, and `__convert_all` form the central scalarization/recomposition path used by casts across element types and widths.
- `_GnuTraits` binds an ABI tag to concrete `_SimdMember`, `_MaskMember`, alignment metadata, and base-class conversions for `simd`/`simd_mask`.
- `_CommonImplBuiltin` implements backend-neutral primitives such as `_S_load`, `_S_store`, `_S_store_bool_array`, and `_S_blend`, with several codegen workarounds guarded by macros.
- `_SimdImplBuiltin` is the main builtin-vector implementation class. It exposes ABI-facing hooks like `_S_broadcast`, `_S_generator`, `_S_load`, masked memory operations, comparisons, arithmetic, reductions, and conversion helpers through trait-selected member aliases.
- The file also declares/defines backend families such as `_CommonImplX86`, `_CommonImplNeon`, `_SimdImplX86`, `_MaskImplX86`, `_SimdImplNeon`, `_MaskImplNeon`, `_SimdImplPpc`, and `_MaskImplPpc`, so builtin-vector logic can be specialized per ISA while still sharing the generic machinery.

## Control Flow
- Most entry points are compile-time dispatchers. Template selection first decides whether the work can stay in vector form or must decompose into scalar lanes.
- `__extract_part` is representative: it short-circuits single-element cases, recursively halves evenly divisible partitions, falls back to constant-propagated element generation when possible, and otherwise uses bitcasts or shuffle generation to extract the requested subvector.
- `__vector_convert` has a large overload set for combining one to many source wrappers into one destination vector. The outer wrapper picks either an x86-specific conversion path or a generic index-sequence expansion path.
- `__convert` normalizes inputs before conversion: arithmetic inputs are directly assembled, raw vector types are wrapped, wrapper inputs are widened/narrowed through `__vector_convert`, and non-vector result types are reconstructed from builtin payloads.
- `__convert_all` partitions a source vector into one or more result chunks. It branches between scalar-array output, single-chunk extraction, x86 widening fast paths, repeated extraction for multi-chunk output, and tail extraction for partial final chunks.
- ABI trait classes then reuse those helpers. For example, `_CommonImplBuiltin::_S_load` and `_S_store` decide between direct memcpy, workaround-specific temporary vector types, or recursive chunk copying; `_SimdImplBuiltin` turns those primitives into public-operation building blocks selected through ABI traits.

## Dependencies
- Includes `<array>`, `<cmath>`, and `<cstdlib>` and assumes the namespace/macro substrate from `simd_detail.h`.
- Relies heavily on internal SIMD support types and traits such as `_VectorTraits`, `_SimdWrapper`, `_BitMask`, `_SimdTraits`, `__vector_type_t`, `__intrinsic_type_t`, `__generate_from_n_evaluations`, `__execute_n_times`, `__vec_shuffle`, and ABI tags that are defined in neighboring experimental SIMD headers.
- ISA-sensitive code paths depend on x86 intrinsic availability macros and helper adapters such as `__to_intrin`, `__intrin_bitcast`, and backend-specific `_CommonImpl*` classes.

## Integration Points
- This file is the main shared substrate for higher-level conversion and storage layers, including `simd_converter.h` and fixed-size tuple composition in `simd_fixed_size.h`.
- Public `simd<_Tp, _Abi>` and `simd_mask<_Tp, _Abi>` objects consume the `_GnuTraits` aliases and `_SimdImplBuiltin` hooks indirectly through ABI trait instantiation.
- Mask load/store, reduction, min/max, blending, and conversion paths defined here are reused by ABI-specific implementations when they need a portable fallback or a common operation contract.

## Risks
- The header is architecture- and compiler-sensitive. Many branches exist solely to avoid poor code generation or miscompilations, so removing a workaround can silently regress performance or correctness on a narrow target/compiler combination.
- Several helpers use `reinterpret_cast`, bitcasts, and memcpy-based storage transfers. Those are intentional, but they make layout assumptions about wrapper types and partial vectors that are easy to break when changing traits.
- `__convert_all` and related helpers contain complicated width arithmetic for partial vectors, chunk counts, offsets, and widening/narrowing cases. Off-by-one errors here would surface as lane mis-ordering or dropped tail elements rather than obvious compile failures.
- Constant-evaluation and runtime paths are intentionally different in places. A change that only tests one mode can regress the other.

## Test/Build Signals
- The entire header is gated by `__cplusplus >= 201703L`, so it is only active in C++17-and-later builds.
- Internal assertions are strong: static assertions validate lane counts, extraction bounds, conversion fit, and ABI assumptions throughout the file.
- Build behavior is shaped by feature macros from `simd_detail.h`, especially `_GLIBCXX_SIMD_X86INTRIN` and the workaround macros for GCC/x86 code generation bugs.
- There is no standalone runtime test logic in this header; validation signals are compile-time success, successful template instantiation for supported ABI/type pairs, and downstream libstdc++ SIMD tests that exercise conversions, loads/stores, masks, and reductions through the public API.
