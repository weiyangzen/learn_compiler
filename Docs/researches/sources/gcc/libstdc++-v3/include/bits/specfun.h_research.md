# Research: sources/gcc/libstdc++-v3/include/bits/specfun.h

## Purpose

This internal libstdc++ header exposes the C++17 mathematical special functions that are surfaced through `<cmath>`. It acts primarily as a façade: it gates the feature with version macros, documents the mathematical contracts, and forwards each public entry point to lower-level implementations in the TR1 `.tcc` files under `__detail`.

## Important APIs/data structures

- Public overload sets for the standard special functions, including `assoc_laguerre`, `assoc_legendre`, `beta`, `comp_ellint_{1,2,3}`, `cyl_bessel_{i,j,k}`, `cyl_neumann`, `ellint_{1,2,3}`, `expint`, `hermite`, `laguerre`, `legendre`, `riemann_zeta`, `sph_bessel`, `sph_legendre`, and `sph_neumann`.
- Float- and long-double-specific convenience overloads such as `assoc_laguerref` and `assoc_laguerrel`, which bypass promotion and call the typed backend directly.
- Template wrappers using `__gnu_cxx::__promote`, `__promote_2`, `__promote_3`, and `__promote_4` to compute a common floating-point type for mixed arguments before dispatching.
- GNU extension entry points near the end of the header for Airy and hypergeometric functions in `std::__detail` / `__gnu_cxx` style extension space, retained even though hypergeometric functions were removed from standardization.

## Control flow

The header first enables the relevant feature-test expectations via `bits/version.h` and rejects unsupported use for older language modes when `__STDCPP_WANT_MATH_SPEC_FUNCS__` is not enabled. After that, each API follows the same pattern:

1. Accept standard-library-facing arguments.
2. Promote integral or mixed floating arguments to a common type with the `__promote*` helpers.
3. Forward the normalized arguments to an implementation function in `std::__detail`.

There is almost no algorithmic work in this file itself. Domain validation is specified in comments and is expected to be enforced by the called implementation templates, which may throw via `<bits/stdexcept_throw.h>`. The repeated wrapper pattern makes this header a dispatch layer rather than a numeric engine.

## Dependencies

- `bits/c++config.h` and `bits/version.h` for ABI, feature, and language-mode configuration.
- `bits/stdexcept_throw.h` for exception support used by backend implementations.
- `bits/stl_algobase.h`, `limits`, and `type_traits` for promotion and generic utility support.
- Numeric backends from `tr1/*.tcc`, including gamma, Bessel, beta, elliptic integral, exponential integral, hypergeometric, Legendre, Laguerre, Hermite, modified Bessel, and zeta implementations.

## Integration points

- Included indirectly by `<cmath>`; the file explicitly warns against direct use.
- Public standard APIs here must align with the contracts and overload sets required by ISO special-function support.
- Backend coupling is tight: every wrapper depends on matching `std::__detail::__...` symbols supplied by the included TR1 implementation files.
- Exception behavior integrates with libstdc++'s internal throw helpers, especially for domain violations documented in the comments.

## Risks

- This file is mostly boilerplate forwarding, so the main risk is interface drift: adding or changing a backend signature requires synchronized wrapper updates.
- Feature gating is sensitive. The preprocessor branch that errors for pre-C++17 usage without `__STDCPP_WANT_MATH_SPEC_FUNCS__` can easily break consumers if surrounding headers change inclusion order.
- Type-promotion correctness is critical. A wrong `__promote_n` choice would silently alter precision, overload resolution, or ABI.
- The large overload surface means regressions are likely to appear as missing overloads or inconsistent exception behavior rather than compile failures inside this header.

## Test/build signals

- Compile-time signal: this header only participates correctly when the language mode and feature-test macro configuration match the expected standard/library combination.
- Build signal: successful integration requires all referenced `tr1/*.tcc` implementation files and their `std::__detail` entry points to remain available.
- Behavioral signal: correctness is driven by numeric regression tests on the public functions, especially domain-error paths and mixed-type promotion cases.
- Documentation in the header explicitly mentions comparison against GSL and Boost, indicating the intended validation style for numeric accuracy.
