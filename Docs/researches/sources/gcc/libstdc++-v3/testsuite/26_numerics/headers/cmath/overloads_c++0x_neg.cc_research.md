# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/cmath/overloads_c++0x_neg.cc

## Purpose
- This file is a libstdc++ testsuite case for `<cmath>` header coverage. It is a negative compile test that expects unsupported overloads or conversions to be rejected in the selected language mode. It also serves as regression coverage for defect or bug IDs 48933.

## Important APIs/Data Structures
- Primary headers under test: <cmath>.
- Key standard-library symbols exercised: std::atan2, std::acosh, std::asinh, std::atanh, std::cbrt, std::copysign, std::erf, std::erfc, std::exp2, std::expm1.
- Local support types used to probe the API surface: Foo.
- Explicit instantiation or template-forcing targets: Foo std::atan2<Foo, Foo>(Foo, Foo), Foo std::acosh<Foo>(Foo), Foo std::asinh<Foo>(Foo), Foo std::atanh<Foo>(Foo).

## Control Flow
- There is no successful runtime path by design. The file injects invalid expressions or declarations and relies on DejaGNU `dg-error` matching to prove the library rejects unsupported usage.

## Dependencies
- Direct includes: <cmath>.
- DejaGNU directives: // { dg-do compile { target c++11 } }, // { dg-require-cmath "" }.

## Integration Points
- Its main integration point is the DejaGNU-driven libstdc++ testsuite itself: the file probes a standard header contract and relies on the harness to classify pass or fail.

## Risks
- Negative tests are brittle against compiler diagnostic wording, source-location movement, and implementation-specific error cascades.
- Compile-only coverage confirms declaration shape and basic constant-expression behavior, but it cannot detect runtime semantic drift.

## Test/Build Signals
- Primary DejaGNU mode: `compile`.
- Directive summary: // { dg-do compile { target c++11 } }, // { dg-require-cmath "" }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `35` expected diagnostic markers.
