# Research: sources/gcc/libstdc++-v3/include/bits/simd_alg.h

## Purpose
`simd_alg.h` provides a small layer of elementwise algorithms for the `<simd>` implementation in C++26 mode. It exposes vector-friendly `min`, `max`, `minmax`, `clamp`, and `select` operations built on lower-level vector/mask primitives from `simd_vec.h`.

## Important APIs/data structures
- `simd::min(const basic_vec&, const basic_vec&)`
- `simd::max(const basic_vec&, const basic_vec&)`
- `simd::minmax(const basic_vec&, const basic_vec&)`
- `simd::clamp(const basic_vec&, const basic_vec&, const basic_vec&)`
- `select(bool, const _Tp&, const _Up&)`
- `select(const basic_mask<_Bytes, _Ap>&, const _Tp&, const _Up&)`
- Namespace re-exports `using simd::min; using simd::max; using simd::minmax; using simd::clamp;` lift the algorithms into `std`.

## Control flow
- `min` and `max` are pure elementwise wrappers around `__select_impl` with the result chosen from the comparison mask `__a < __b`.
- `minmax` simply composes `min` and `max`, returning a `pair` of vectors.
- `clamp` first checks the precondition `none_of(__lo > __hi)` through `__glibcxx_simd_precondition`, then computes `max(__lo, min(__hi, __v))`.
- Scalar `select(bool, ...)` falls back to the ordinary ternary operator and returns the common decayed type.
- Masked `select(mask, ...)` delegates to `__select_impl`, letting the lower vector layer handle vector, scalar, or mixed operand forms.

## Dependencies
- The file is active only under `__cplusplus >= 202400L`.
- It includes `"simd_vec.h"`, so all concrete vector/mask storage and `__select_impl` behavior live elsewhere.
- It depends on `__glibcxx_simd_precondition` and `none_of`, which are established in the broader `<simd>` implementation stack.

## Integration points
- This header is a thin algorithm veneer over `basic_vec` and `basic_mask`.
- It complements lower-level storage, load/store, and trait headers by providing the elementwise algorithm surface expected by `<simd>`.
- Because it re-exports into `std`, it is part of the user-visible API when `<simd>` is enabled in C++26 mode.

## Risks
- Semantics rely on `operator<`, `none_of`, and `__select_impl` from the vector layer; bugs there propagate directly into these algorithms.
- `clamp` uses a runtime/assert-style precondition rather than a compile-time constraint, so incorrect bounds can escape until execution or testing configuration.
- The file is small but ABI-sensitive because it returns `basic_vec` and `pair<basic_vec, basic_vec>` inline from headers.

## Test/build signals
- Build availability is entirely gated by C++26 mode.
- Useful tests are straightforward semantic checks: lane-wise `min/max`, `minmax` ordering, `clamp` bound enforcement, scalar `select`, and mask-driven `select`.
- Because the functions are `constexpr` and `always_inline`, compile-time evaluation tests are especially relevant.
