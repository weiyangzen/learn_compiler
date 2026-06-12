# Research: sources/gcc/libstdc++-v3/include/experimental/bits/simd_converter.h

## Purpose
This header centralizes type- and ABI-aware conversions between SIMD storage forms. Its job is to turn scalar values, native-register SIMD members, and tuple-backed `fixed_size` members into each other while preserving element counts and delegating to cheaper backend-specific conversions when available.

## Important APIs/Data Structures
- `__converter_fallback` is the generic scalar-lane fallback: it iterates `_Np` elements and writes converted lanes into a destination member via `_M_set`.
- The file is almost entirely a family of `_SimdConverter<_From, _FromAbi, _To, _ToAbi>` specializations.
- Scalar-specialized converters cover scalar-to-scalar, scalar-to-native, scalar-to-`fixed_size<1>`, and `fixed_size<1>`-to-scalar cases.
- Native-to-native converters split into two categories: non-SVE paths that use `__vector_convert` directly, and SVE-involved paths that force lane-wise fallback.
- The largest specialization handles `fixed_size<_Np>` to `fixed_size<_Np>` conversion. It uses `__fixed_size_storage_t`, `_SimdTuple`, `_FirstAbi`, tuple size metadata, and helper utilities such as `__convert_all`, `__to_simd_tuple`, `__simd_tuple_concat`, `__simd_tuple_pop_front`, and `__get_tuple_at`.
- Two bridging specializations convert between native-register storage and `simd_abi::fixed_size<_Np>` storage when element counts match.

## Control Flow
- Conversion selection is almost entirely compile-time. Partial specialization chooses the high-level strategy based on source ABI, destination ABI, element type identity, fixed-size involvement, and SVE participation.
- Simple cases return immediately: scalar-to-scalar is a `static_cast`, and scalar-to-native assembles a vector from variadic scalar arguments with a size-matching `static_assert`.
- Native-to-native conversion uses `__vector_convert` when neither side is fixed-size/scalar and SVE is not involved; otherwise it falls back to `__converter_fallback`.
- The `fixed_size<_Np>` to `fixed_size<_Np>` specialization has the richest control flow:
- It first peels off trivial/cheap cases such as identical types, SVE fallback, same-size integral signedness casts via `__bit_cast`, and all-scalar tuple storage.
- When source and destination first chunks have the same width, it converts the first native chunk and recurses on the remainder tuple if necessary.
- When one source chunk expands into multiple destination chunks, it uses `__convert_all` to generate arrays of converted native chunks, then rebuilds the output tuple with `__to_simd_tuple` and optional recursive remainder conversion.
- When multiple source chunks need to be combined into one destination chunk, it collects the required number of tuple members with `__call_with_n_evaluations`, converts them through the native converter, and recursively converts any remaining tail.
- Native-to-fixed-size and fixed-size-to-native bridges either convert directly for one-chunk tuples or materialize/recompose temporary fixed-size storage when tuple chunking differs.

## Dependencies
- Depends on the surrounding SIMD support layer for `_SimdConverter` declarations, `simd_size_v`, `_SimdTraits`, `__fixed_size_storage_t`, `_SimdTuple`, `__vector_convert`, `__convert_all`, tuple utility functions from `simd_fixed_size.h`, and low-level wrappers from `simd_builtin.h`.
- Uses C++ type traits such as `enable_if_t`, `is_same_v`, `conjunction_v`, `disjunction_v`, `is_integral_v`, `is_floating_point_v`, and `is_unsigned_v`.
- Uses architecture capability state indirectly through `__have_sve`, which changes several supposedly-generic conversions into sequential lane-wise fallback.

## Integration Points
- This is the conversion engine behind higher-level casts between `simd` and `simd_mask` representations that need ABI retargeting or element-type changes.
- It depends on the tuple decomposition model from `simd_fixed_size.h` and on vector conversion primitives from `simd_builtin.h`, making it the bridge between register-native and aggregate-fixed-size storage.
- Public conversion facilities such as static/resizing SIMD casts ultimately rely on these specializations to map source storage to destination storage without each ABI reimplementing the full matrix.

## Risks
- The template matrix is dense and easy to perturb accidentally. A new specialization or a loosened constraint can shadow an existing path and silently change which conversion strategy gets instantiated.
- `fixed_size` recursion mixes tuple sizes, offsets, and partial native chunk widths. Bugs here can preserve the total element count while corrupting chunk boundaries or lane order.
- Several fast paths assume equal element counts and enforce that with `static_assert`. Any future caller expecting truncation or implicit padding at this layer will fail hard.
- The SVE fallback path preserves correctness but changes performance characteristics significantly; target-dependent regressions may only appear on ARM SVE builds.

## Test/Build Signals
- The header is active only for C++17 and later via the enclosing `__cplusplus >= 201703L` guard.
- Compile-time checks are prominent: size-equality assertions, same-type pack assertions, and ABI eligibility constraints prevent unsupported conversions from instantiating.
- There is no direct test harness in the file. Useful signals come from successful instantiation of the conversion templates and from downstream SIMD API tests that exercise scalar/native/fixed-size casting across x86, ARM, and partial-width ABI configurations.
