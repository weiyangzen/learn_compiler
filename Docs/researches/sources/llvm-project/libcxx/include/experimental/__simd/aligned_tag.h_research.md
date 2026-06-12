# Research: sources/llvm-project/libcxx/include/experimental/__simd/aligned_tag.h

## Purpose
`sources/llvm-project/libcxx/include/experimental/__simd/aligned_tag.h` is part of libc++'s experimental Parallelism TS SIMD implementation. It contributes ABI tags, storage, traits, references, or load/store policy used by `simd` and `simd_mask` when C++17 experimental support is enabled.

## Important APIs/Data Structures
- `element_aligned_tag`, `vector_aligned_tag`, and `overaligned_tag<N>` model SIMD load/store alignment flags.
- Each tag exposes `__alignment` and `__apply`, and specializes `is_simd_flag_type_v` so constructors accept it.
- Declared classes/structs observed in this file: `element_aligned_tag`, `_Tp`, `_Up`, `vector_aligned_tag`, `overaligned_tag`.

## Control Flow
- Compilation is gated by `_LIBCPP_STD_VER >= 17` and `_LIBCPP_ENABLE_EXPERIMENTAL`; otherwise the header contributes only guards and includes.
- Template use flows from public `simd`/`simd_mask` constructors through traits into ABI-specific storage and operation specializations.

## Dependencies
- Key includes: `__config`, `__cstddef/size_t.h`, `__memory/assume_aligned.h`, `__type_traits/remove_const.h`, `experimental/__simd/traits.h`.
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
