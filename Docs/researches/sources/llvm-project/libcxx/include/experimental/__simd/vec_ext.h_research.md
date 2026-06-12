# Research: sources/llvm-project/libcxx/include/experimental/__simd/vec_ext.h

## Purpose
`sources/llvm-project/libcxx/include/experimental/__simd/vec_ext.h` is part of libc++'s experimental Parallelism TS SIMD implementation. It contributes ABI tags, storage, traits, references, or load/store policy used by `simd` and `simd_mask` when C++17 experimental support is enabled.

## Important APIs/Data Structures
- Specializes `simd_abi::__vec_ext<N>` and marks valid vector-extension ABI tags for 1..32 lanes.
- Implements vector-extension storage using Clang/GCC `__vector_size__` plus simd and mask operations for broadcast, generate, load, store, increment, decrement, negate, bitwise-not, and unary-minus.
- Declared classes/structs observed in this file: `__vec_ext`, `_Tp`, `__simd_storage`, `__mask_storage`, `__simd_operations`, `_Generator`, `_Up`, `__mask_operations`.

## Control Flow
- Compilation is gated by `_LIBCPP_STD_VER >= 17` and `_LIBCPP_ENABLE_EXPERIMENTAL`; otherwise the header contributes only guards and includes.
- Template use flows from public `simd`/`simd_mask` constructors through traits into ABI-specific storage and operation specializations.

## Dependencies
- Key includes: `__assert`, `__bit/bit_ceil.h`, `__config`, `__cstddef/size_t.h`, `__type_traits/integral_constant.h`, `__utility/forward.h`, `__utility/integer_sequence.h`, `experimental/__simd/declaration.h`, `experimental/__simd/traits.h`, `experimental/__simd/utility.h`.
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
