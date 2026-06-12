# Research: sources/gcc/libstdc++-v3/include/bits/uniform_int_dist.h

## Purpose
`uniform_int_dist.h` implements `std::uniform_int_distribution`, the libstdc++ integer distribution that maps outputs from a uniform random bit generator into an inclusive integer interval `[a, b]` without bias.

## Important APIs/data structures
- C++20 concept `uniform_random_bit_generator` formalizes the generator contract: invocable, unsigned result type, `min()`, `max()`, and `min() < max()`.
- `std::__detail::_Power_of_2` is a utility used by bulk generation to detect efficient mask-based downscaling cases.
- `uniform_int_distribution<_IntType>` is the main distribution class, restricted to integral result types with a `static_assert`.
- Nested `param_type` stores the inclusive range endpoints `_M_a` and `_M_b`, exposes `a()`/`b()`, and asserts `a <= b`.
- Distribution methods include `operator()(URBG&)`, `operator()(URBG&, const param_type&)`, `__generate(...)`, and `__generate_impl(...)`.
- Private static `_S_nd<_Wp, _Urbg, _Up>` implements Lemire’s nearly divisionless downscaling algorithm using a double-width unsigned type.

## Control flow
- Construction is parameter-centric: the distribution stores a `param_type _M_param`, and the zero-argument generation overload forwards to the parameterized overload.
- `operator()(URBG&, param_type)` computes three ranges:
  - generator range `__urngrange = max - min`
  - requested output range `__urange = b - a`
  - common unsigned working types via `make_unsigned` and `common_type`
- If the generator range is larger than the requested range, the code downscales:
  - for exact 64-bit or 32-bit full-range generators, it prefers `_S_nd` with 128-bit or 64-bit intermediates when available;
  - otherwise it falls back to rejection sampling based on a computed scaling factor and cutoff `__past`.
- If the generator range is smaller than the requested range, it upscales recursively by composing a higher-part sample from another `operator()` call over a reduced range and a low-part sample from the generator, retrying on wraparound or overflow artifacts.
- If the ranges match exactly, it just normalizes by subtracting `min()` from the generator result.
- `__generate_impl` repeats the same three-case strategy over an iterator range. It adds a fast path when both the generator domain and destination domain sizes are powers of two, allowing masking instead of division/rejection.

## Dependencies
- Standard/internal headers: `<type_traits>`, `<ext/numeric_traits.h>`, optional `<concepts>`, and `bits/concept_check.h`.
- Relies on `__gnu_cxx::__int_traits` for integral limits and bit-width metadata.
- Uses libstdc++ debug/assertion facilities such as `__glibcxx_assert` and concept-check macros.
- The public streaming operators are not in this file; comments state `operator!=`, `operator<<`, and `operator>>` are defined in `<bits/random.h>`.

## Integration points
- This header is an internal component behind the public `<random>` API.
- The distribution is parameterized on user-supplied uniform random bit generators and assumes their `min()`/`max()` are compile-time-usable in the scalar generation path.
- Bulk generation overloads support filling iterator or raw-pointer ranges and are likely used by higher-level random utilities inside libstdc++.
- The C++20 `uniform_random_bit_generator` concept here can be reused by other random facilities when concepts are enabled.

## Risks
- Correctness depends on subtle unsigned arithmetic, wraparound behavior, and exact range calculations. Small edits can introduce statistical bias instead of obvious failures.
- `_S_nd` requires a working type exactly twice as wide as the generator output type. On targets lacking `__int128` or exact-width macros, the implementation falls back to slower division-based paths.
- The upscaling branch is recursive through `operator()`, which is correct but makes the reasoning path less obvious and more sensitive to changes in parameter conversion.
- `param_type` enforces `a <= b` only with `__glibcxx_assert`, so invalid inputs may only be trapped in assertion-enabled builds.

## Test/build signals
- Compile-time checks enforce integral result types and generator ordering assumptions.
- Comments cite Lemire’s 2019 paper “Fast Random Integer Generation in an Interval,” making the intended algorithmic basis explicit.
- The implementation contains target-sensitive compile-time branches for 32-bit, 64-bit, and `__int128` support, so build coverage across architectures matters.
- No local tests appear here; validation would come from `<random>` conformance and statistical tests elsewhere in libstdc++.
