# Research: sources/llvm-project/libcxx/include/experimental/__simd/traits.h

## Purpose
`sources/llvm-project/libcxx/include/experimental/__simd/traits.h` is part of libc++'s experimental Parallelism TS SIMD implementation. It contributes ABI tags, storage, traits, references, or load/store policy used by `simd` and `simd_mask` when C++17 experimental support is enabled.

## Important APIs/Data Structures
- Defines trait variables and wrappers: `is_abi_tag`, `is_simd`, `is_simd_mask`, `is_simd_flag_type`, `simd_size`, and `memory_alignment`.
- `simd_size_v` reads ABI lane counts and `memory_alignment_v` computes a power-of-two byte alignment for vectors and masks.
- Declared classes/structs observed in this file: `_Tp`, `is_abi_tag`, `is_simd`, `is_simd_mask`, `is_simd_flag_type`, `_Abi`, `simd_size`, `_Up`, `memory_alignment`.

## Control Flow
- Compilation is gated by `_LIBCPP_STD_VER >= 17` and `_LIBCPP_ENABLE_EXPERIMENTAL`; otherwise the header contributes only guards and includes.
- Template use flows from public `simd`/`simd_mask` constructors through traits into ABI-specific storage and operation specializations.

## Dependencies
- Key includes: `__bit/bit_ceil.h`, `__config`, `__cstddef/size_t.h`, `__type_traits/integral_constant.h`, `__type_traits/is_same.h`, `experimental/__simd/declaration.h`, `experimental/__simd/utility.h`.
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
