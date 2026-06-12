# Research: sources/llvm-project/libcxx/include/experimental/__simd/utility.h

## Purpose
`sources/llvm-project/libcxx/include/experimental/__simd/utility.h` is part of libc++'s experimental Parallelism TS SIMD implementation. It contributes ABI tags, storage, traits, references, or load/store policy used by `simd` and `simd_mask` when C++17 experimental support is enabled.

## Important APIs/Data Structures
- Defines internal predicates such as `__is_vectorizable_v`, `__is_non_narrowing_convertible_v`, `__can_broadcast_v`, and `__can_generate_v`.
- Provides `__choose_mask_type` and `__set_all_bits` to map lane element sizes to integer mask storage.
- Declared classes/structs observed in this file: `_Tp`, `_From`, `_To`, `_Up`, `_Generator`.

## Control Flow
- Compilation is gated by `_LIBCPP_STD_VER >= 17` and `_LIBCPP_ENABLE_EXPERIMENTAL`; otherwise the header contributes only guards and includes.
- Template use flows from public `simd`/`simd_mask` constructors through traits into ABI-specific storage and operation specializations.

## Dependencies
- Key includes: `__config`, `__cstddef/size_t.h`, `__type_traits/is_arithmetic.h`, `__type_traits/is_const.h`, `__type_traits/is_constant_evaluated.h`, `__type_traits/is_convertible.h`, `__type_traits/is_same.h`, `__type_traits/is_unsigned.h`, `__type_traits/is_volatile.h`, `__type_traits/void_t.h`, `__utility/declval.h`, `__utility/integer_sequence.h`.
- Important conditions: `#if _LIBCPP_STD_VER >= 17 && defined(_LIBCPP_ENABLE_EXPERIMENTAL)`.

## Integration Points
- Integrates with the other `experimental/__simd` headers through `declaration.h`, `traits.h`, ABI-specific operation traits, and the `std::experimental::parallelism_v2` namespace.
- Public users normally reach this file through the experimental SIMD umbrella headers; direct inclusion still relies on libc++ feature macro gating.

## Risks
- The implementation is marked incomplete with TODOs in several SIMD files; ABI tag choices and target width assumptions are intentionally provisional.
- Lane access and vector-extension storage depend on compiler vector extensions, assertion modes, and exact mask bit representation.

## Test/Build Signals
- Build signal: successful preprocessing/compilation of translation units that include this header under the relevant language modes and feature macros.
- Test signal: libc++ experimental SIMD tests should instantiate scalar and vector ABI variants, exercise load/store flags, lane references, masks, and unary operations.
