# Research: sources/gcc/libstdc++-v3/include/experimental/bits/simd_scalar.h

## Purpose
This header defines the scalar ABI backend for libstdc++'s experimental SIMD library. It gives the library a size-1 `simd`/`simd_mask` implementation that behaves like scalar C++ while still satisfying the same internal ABI contracts as vector backends. It also serves as a baseline fallback for many operations and as the semantic reference used by generic dispatch layers.

## Important APIs and Data Structures
- `__promote_preserving_unsigned` is a key helper that preserves unsigned semantics for small integer arithmetic before C++'s integral promotions can turn operations into signed-`int` UB.
- `simd_abi::_Scalar` defines the scalar ABI tag:
  - `_S_size`, `_S_full_size`, `_S_is_partial`
  - `_IsValid`, `_IsValidSizeFor`, `_S_is_valid_v`
  - `_CommonImpl`, `_SimdImpl`, `_MaskImpl`
  - `__traits<_Tp>` defining scalar storage and mask member types
- `_CommonImplScalar` implements common scalar storage helpers like `_S_store` and delegates bool-array storage to builtin helpers.
- `_SimdImplScalar` implements the full scalar value backend:
  - data movement: `_S_broadcast`, `_S_generator`, `_S_load`, `_S_masked_load`, `_S_store`, `_S_masked_store`
  - arithmetic, bitwise, shifts, comparisons, masked assignment, increment/decrement
  - math entry points `_S_<cmath-name>` that mostly call `std::<name>`
- `_MaskImplScalar` implements scalar mask behavior with `bool` storage and mask queries such as `_S_all_of`, `_S_any_of`, `_S_none_of`, `_S_popcount`, and find-first/find-last-set.

## Control Flow
- The ABI contract is trivial by design: scalar vectors always have size 1 and are never partial.
- Data access methods load or store only the first element, with masks reducing to a single `bool` branch.
- Arithmetic methods mostly return direct scalar operations, but for `+`, `-`, `*`, `/`, `%`, and shifts they call `__promote_preserving_unsigned` first so small unsigned operands do not pass through signed overflow during integral promotion.
- Math methods are largely thin wrappers around the corresponding `std::<cmath>` functions. This backend intentionally delegates math semantics to the standard library rather than reimplementing them.
- Some operations return tuple-like storage wrappers for integer-valued outputs, such as `_S_ilogb`, `_S_lrint`, `_S_llrint`, `_S_lround`, `_S_llround`, and exponent arguments to `_S_ldexp`/`_S_scalbn`/`_S_scalbln`.
- Mask control flow is minimal:
  - masked load/store/assign are single `if (__k)` branches
  - `all_of` and `any_of` both equal the stored bool
  - `none_of` negates it
  - `some_of` is always false because a one-lane mask cannot be partially set
  - `popcount` is `0` or `1`
  - first/last-set both return `0`, consistent with size-1 masks when queried in valid contexts

## Dependencies
- Requires C++17 or later.
- Includes `<cmath>` and relies on many `std` math/classification routines.
- Depends on surrounding SIMD infrastructure for `simd`, `simd_mask`, `_BitMask`, `_SimdTuple`, `_InvalidTraits`, `__is_vectorizable`, and common helper macros/assertions.
- Uses `__builtin_memcpy` for raw scalar storage.

## Integration Points
- This file is the backend for `simd_abi::scalar`, which is used directly by scalar `simd<T, simd_abi::scalar>` and indirectly by code that decomposes wider vectors into scalar chunks.
- `simd_math.h` explicitly routes scalar math calls to `_Abi::_SimdImpl::_S_*`; for scalar ABI, those calls land here.
- Conversion and mask logic throughout the SIMD library depends on `__traits<_Tp>` definitions from `simd_abi::_Scalar`.
- The scalar backend also acts as the behavior model that other architecture-specific files are expected to match when correcting hardware quirks.

## Risks
- Because this header is the semantic baseline, bugs here would contaminate both direct scalar ABI behavior and any generic code paths that use scalar decomposition as fallback.
- `__promote_preserving_unsigned` is subtle but central; removing or misapplying it would reintroduce UB for small unsigned arithmetic and shifts.
- `find_first_set` and `find_last_set` always returning `0` assumes callers only use them on non-empty scalar masks; misuse elsewhere would not be caught here.
- Many math behaviors are delegated to the platform `std` implementation, so observable results can vary with libc and compiler settings.

## Test/Build Signals
- Header is active only under `#if __cplusplus >= 201703L`.
- Numerous functions are `constexpr`, which means both compile-time and runtime evaluation paths matter for coverage.
- Inline comments explicitly document the unsigned-promotion workaround as a semantic fix, making arithmetic on small unsigned types a clear regression hotspot.
- The file states that `frexp`, `modf`, and `copysign` are implemented in `simd_math.h`, so scalar math coverage depends on cross-header interaction rather than this file alone.
