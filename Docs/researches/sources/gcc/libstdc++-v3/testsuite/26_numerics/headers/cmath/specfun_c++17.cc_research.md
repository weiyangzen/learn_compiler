# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/cmath/specfun_c++17.cc

## Purpose
- This file is a libstdc++ testsuite case for `<cmath>` header coverage. It validates that the C++17 special math functions are declared and callable.

## Important APIs/Data Structures
- Primary headers under test: <cmath>.
- Key standard-library symbols exercised: std::assoc_laguerre, std::assoc_legendre, std::beta, std::comp_ellint_1, std::comp_ellint_2, std::comp_ellint_3, std::cyl_bessel_i, std::cyl_bessel_j, std::cyl_bessel_k, std::cyl_neumann.

## Control Flow
- There is no successful runtime path by design. The file injects invalid expressions or declarations and relies on DejaGNU `dg-error` matching to prove the library rejects unsupported usage.

## Dependencies
- Direct includes: <cmath>.
- DejaGNU directives: // { dg-do compile }.

## Integration Points
- Its main integration point is the DejaGNU-driven libstdc++ testsuite itself: the file probes a standard header contract and relies on the harness to classify pass or fail.

## Risks
- Negative tests are brittle against compiler diagnostic wording, source-location movement, and implementation-specific error cascades.
- Compile-only coverage confirms declaration shape and basic constant-expression behavior, but it cannot detect runtime semantic drift.

## Test/Build Signals
- Primary DejaGNU mode: `compile`.
- Directive summary: // { dg-do compile }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `23` expected diagnostic markers.
