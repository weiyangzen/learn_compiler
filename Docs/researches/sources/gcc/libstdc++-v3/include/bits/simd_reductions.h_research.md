# Research: sources/gcc/libstdc++-v3/include/bits/simd_reductions.h

## Purpose
This header provides the public reduction API for C++26 `<simd>` vectors. It exposes generic reduction, masked reduction, and ordered min/max reductions while delegating the actual execution strategy to `basic_vec`.

## Important APIs/data structures
- `reduce(const basic_vec<_Tp, _Ap>&, _BinaryOperation = plus<>{})`.
- Masked `reduce(...)` with an identity element and `basic_vec::mask_type`.
- `reduce_min(...)` and `reduce_max(...)`, each with masked and unmasked overloads.
- The key data structure is `basic_vec<_Tp, _Ap>` from `simd_vec.h`; this header adds only algorithm wrappers around it.

## Control flow
- Unmasked `reduce` forwards directly to `__x._M_reduce(__binary_op)`.
- Masked `reduce` first uses `__select_impl(__mask, __x, __identity_element)` to replace inactive lanes, then calls unmasked `reduce`.
- `reduce_min` and `reduce_max` build lane-wise comparator lambdas that choose one of two vectors with `__select_impl(__a < __b, ...)`, then feed those lambdas into `reduce`.
- Masked `reduce_min` and `reduce_max` first fill inactive lanes with `numeric_limits<_Tp>::max()` or `lowest()` respectively, then reuse the same comparator-based reduction path.

## Dependencies
- Includes `simd_vec.h`.
- Uses `basic_vec`, `basic_vec::mask_type`, `__select_impl`, `type_identity_t`, `numeric_limits`, and the internal `__default_identity_element` helper.
- Depends on the `__reduction_binary_operation` concept and `totally_ordered` constraints defined elsewhere in the `<simd>` implementation.

## Integration points
- This header is the public entry point that turns `basic_vec::_M_reduce` into standard `<simd>` algorithms.
- Masked reductions rely on mask-selection behavior implemented jointly by `simd_mask.h` and `simd_vec.h`.
- Performance and correctness are largely determined by the reduction kernels in `simd_vec.h`, especially special handling for power-of-two sizes, partial vectors, and x86-specific reduction patterns.

## Risks
- Masked reductions are only as correct as the supplied identity element. The default path uses `__default_identity_element`, but custom binary operations can produce surprising results if their identity is wrong or absent.
- `reduce_min`/`reduce_max` on masked vectors assume inactive lanes can be neutralized with extreme numeric limits; that is valid for totally ordered numeric domains but tightly coupled to those constraints.
- Comparator lambdas reduce vectors, not scalars, so backend issues in `__select_impl` or vector comparisons can surface here even though this file is small.

## Test/build signals
- Entire header is gated on C++26.
- The implementation is intentionally thin, so tests should focus on behavior across ABI widths, masked vs. unmasked reductions, custom binary operations, and partial vectors.
- `[[gnu::always_inline]]` on all overloads indicates that runtime behavior should primarily reflect `basic_vec::_M_reduce` codegen rather than wrapper overhead.
