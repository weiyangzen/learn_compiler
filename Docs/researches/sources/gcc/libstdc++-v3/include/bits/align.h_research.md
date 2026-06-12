# Research: sources/gcc/libstdc++-v3/include/bits/align.h

## Purpose
This header provides low-level pointer-alignment helpers used by memory facilities. It implements `std::align` and conditionally exposes newer alignment helpers that let callers assert or test alignment properties without reimplementing bit logic.

## Important APIs/data structures
- `void* align(size_t __align, size_t __size, void*& __ptr, size_t& __space) noexcept`
  - Computes the first aligned address within a buffer and shrinks `__space` by the bytes consumed to reach that alignment.
- `template<size_t _Align, class _Tp> constexpr _Tp* assume_aligned(_Tp* __ptr) noexcept`
  - Available only when `__glibcxx_assume_aligned` is enabled.
  - Uses `std::has_single_bit` for a compile-time power-of-two check and forwards to `__builtin_assume_aligned` outside constant evaluation.
- `template<size_t _Align, class _Tp> inline bool is_sufficiently_aligned(_Tp* __ptr)`
  - Available only when `__glibcxx_is_sufficiently_aligned` is enabled.
  - Performs a direct modulus test on the pointer value.

There are no custom structs or classes; the data model is raw pointer-plus-size arithmetic.

## Control flow
- `align` first rejects impossible requests with `if (__space < __size) return nullptr;`.
- It converts the pointer to an integer, rounds up to the requested alignment, computes the adjustment, and rejects the request if the aligned block would overrun the remaining buffer.
- On success it mutates both `__ptr` and `__space` and returns the aligned address.
- `assume_aligned` has a split path:
  - In constant evaluation, it returns the pointer unchanged.
  - Otherwise it asserts the runtime alignment in debug builds and passes the pointer to the compiler builtin.
- `is_sufficiently_aligned` is a direct predicate with no fallback path.

## Dependencies
- `<bit>` for `std::has_single_bit`.
- `<debug/assertions.h>` for `_GLIBCXX_DEBUG_ASSERT`.
- `<bits/version.h>` for feature gating macros such as `__glibcxx_assume_aligned` and `__glibcxx_is_sufficiently_aligned`.

## Integration points
- Internal dependency of memory-oriented headers that need standards-conforming alignment behavior.
- `assume_aligned` integrates directly with compiler optimization through `__builtin_assume_aligned`.
- The functions rely on libstdc++ feature macros to expose only the APIs supported in the configured language mode.

## Risks
- `align` assumes the alignment argument is meaningful for the bit-rounding expression; misuse by callers can still produce undefined or nonsensical results even though the standard requires valid alignment values.
- `assume_aligned` is intentionally aggressive: if a caller lies about alignment, optimization based on the builtin can make failures hard to diagnose.
- Debug checking exists only for non-constant-evaluated `assume_aligned`; production builds rely on caller correctness.

## Test/build signals
- Strong feature-gate signals from `__glibcxx_assume_aligned` and `__glibcxx_is_sufficiently_aligned`.
- Compile-time validation via `static_assert(std::has_single_bit(_Align))`.
- Debug-mode signal via `_GLIBCXX_DEBUG_ASSERT`.
- No dedicated tests are embedded; the header is primarily verified by successful compilation and standards-mode availability.
