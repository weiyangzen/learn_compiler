# Research: sources/gcc/libstdc++-v3/include/experimental/bits/simd_math.h

## Purpose
This header provides the public-facing math layer for libstdc++'s experimental `simd` types. It maps the standard `<cmath>` API shape onto `simd` and `simd_mask` values, selecting ABI-specific implementations when they exist and supplying generic vector algorithms when a backend lacks a native implementation. It is the main bridge between user-visible `std::experimental::simd` math functions and backend hooks such as `_Abi::_SimdImpl::_S_*`.

## Important APIs and Data Structures
- `_Math_return_type` and `_Math_return_type_t` compute the correct return type for math overloads. Scalar `double` results map back to `simd<_Tp, _Abi>`, scalar `bool` results map to `simd_mask<_Tp, _Abi>`, and other result types become `fixed_size_simd`.
- `_Extra_argument_type` adapts secondary arguments for binary and ternary math functions, including pointer outputs like `int*` for `remquo` and vectorized integer outputs for `frexp`.
- `_GLIBCXX_SIMD_MATH_CALL_`, `_GLIBCXX_SIMD_MATH_CALL2_`, and `_GLIBCXX_SIMD_MATH_CALL3_` generate the bulk of overloads by forwarding to `_Abi::_SimdImpl::_S_<name>`.
- `__cosSeries` and `__sinSeries` implement tuned polynomial approximations for reduced-range sine and cosine.
- `_Folded<_Tp, _Abi>` stores reduced trigonometric input plus the recovered quadrant.
- `__fold_input` performs range reduction for `sin` and `cos` on `float` and `double`, using different constants and reduction schemes by precision and magnitude.
- `__extract_exponent_as_int`, `__getexp`, and `__getmant_avx512` support exponent and mantissa extraction for `frexp` and `logb`.
- `__fixed_size_apply` decomposes fixed-size ABI values into backend chunks and re-applies an operation chunk-wise.
- `__hypot` implements 2-argument and 3-argument generic hypot algorithms with explicit scaling, subnormal handling, and IEC 559 fixups.

## Control Flow
- Most functions are generated through macros and take the same route:
  1. Constrain to floating-point element types.
  2. Determine result shape via `_Math_return_type_t`.
  3. Forward to `_Abi::_SimdImpl::_S_*` on the underlying ABI storage.
- `sin` and `cos` have custom control flow instead of pure forwarding:
  1. For scalar and fixed-size ABIs, they delegate directly to backend `_S_sin` or `_S_cos`.
  2. For wider native ABIs, they reduce inputs into `[-pi/4, pi/4]` with `__fold_input`.
  3. They select `__sinSeries` or `__cosSeries` per lane based on quadrant.
  4. They restore the final sign via bitwise sign-mask logic.
  5. Large `float` inputs are promoted to `double` before evaluation.
- `frexp` is multi-tiered:
  1. Scalar values call `std::frexp`.
  2. SVE lanes fall back to per-element scalar calls.
  3. Fixed-size ABIs call backend `_S_frexp`.
  4. AVX-512 targets use exponent/mantissa intrinsics.
  5. Other backends use a bit-level fallback that handles normals, zeros, subnormals, infinities, and NaNs explicitly.
- `logb` follows a similar tiered structure: scalar, fixed-size backend, AVX-512 intrinsics, then generic bit-manipulation fallback.
- `modf` computes `trunc(__x)`, stores the integral part, derives the fractional part, and fixes the infinity case when finite-math assumptions are disabled.
- `hypot` and `hypot(x,y,z)` use chunk decomposition for fixed-size ABIs and otherwise run a scaling algorithm that avoids overflow/underflow, adds special NEON handling for ARMv7 without subnormals, and applies IEC 559 corner-case fixups when enabled.
- `copysign`, `signbit`, `isinf`, and `isnan` contain local special cases because type traits, integer behavior, or old libc declarations make the generic macro route insufficient.

## Dependencies
- Requires C++17 or later.
- Includes `<utility>` and `<iomanip>`, and depends heavily on surrounding SIMD internals supplied by sibling headers: `simd`, `simd_mask`, ABI traits, wrapper accessors like `__data`, mask operations, `where`, `split`, `static_simd_cast`, and fixed-size storage helpers.
- Uses standard math functions from `std` as scalar references and fallbacks.
- Contains optional x86 AVX-512 paths guarded by `_GLIBCXX_SIMD_X86INTRIN`, `__have_avx512f`, and `__have_avx512vl`.
- Contains ABI classification branches such as `__is_scalar_abi`, `__is_fixed_size_abi_v`, `__is_sve_abi`, and `__is_neon_abi`.

## Integration Points
- Backends integrate by implementing `_Abi::_SimdImpl::_S_*` entry points for math and classification operations.
- Higher-level `std::experimental::simd` math calls resolve here first; this header is effectively the dispatch layer that converts API calls into backend storage operations.
- Fixed-size ABI values integrate through `__fixed_size_apply`, which lets this file reuse native ABI implementations chunk by chunk.
- SVE integrates specially in `frexp`, where the file intentionally chooses scalar per-lane fallback instead of backend hooks.
- Architecture-specific headers such as `simd_scalar.h`, `simd_neon.h`, `simd_ppc.h`, and `simd_sve.h` provide many of the `_S_*` hooks that this file invokes.

## Risks
- The macro-generated API surface is dense; errors in `_Math_return_type`, `_Extra_argument_type`, or forwarding macros would propagate across many math functions at once.
- Trigonometric range reduction is numerically delicate. The file uses multiple reduction strategies and precision-specific constants, so regressions can show up only for large magnitudes or mixed-quadrant vectors.
- `frexp`, `logb`, and `hypot` contain architecture- and mode-dependent branching for AVX-512, SVE, NEON, `__FAST_MATH__`, `__FINITE_MATH_ONLY__`, and IEC 559 behavior; the observable result can vary across build configurations.
- The generic bitwise floating-point manipulations assume binary32/binary64 layouts in many fallback paths; non-IEC layouts receive narrower support and explicit special casing.
- Fixed-size chunk decomposition can hide backend mismatches because behavior may differ from true native wide-vector implementations.

## Test/Build Signals
- Header is gated by `#if __cplusplus >= 201703L`.
- Multiple compile-time feature checks select implementations: `_GLIBCXX_SIMD_X86INTRIN`, `__have_avx512f`, `__have_avx512vl`, `__have_neon`, `__have_neon_a32`, `__have_neon_a64`, `__FAST_MATH__`, `__FINITE_MATH_ONLY__`, and `__STDC_IEC_559__`.
- The file contains explicit comments referencing standards and bug context, including `[parallel.simd.math]` coverage gaps and `FIXME: enable after PR77776 is resolved`, which are strong indicators of known test-sensitive areas.
- Because this file is header-only and dispatch-heavy, build confidence depends on template instantiation across multiple ABIs and math modes rather than a separate compilation unit.
