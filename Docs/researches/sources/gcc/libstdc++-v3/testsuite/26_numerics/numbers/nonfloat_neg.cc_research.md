# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/numbers/nonfloat_neg.cc

## Purpose
- This file is a libstdc++ testsuite case for `std::numbers` constants. It is a negative compile test proving non-floating template arguments are rejected.

## Important APIs/Data Structures
- Primary headers under test: <numbers>.
- Key standard-library symbols exercised: std::numbers.
- Local support types used to probe the API surface: S.

## Control Flow
- There is no successful runtime path by design. The file injects invalid expressions or declarations and relies on DejaGNU `dg-error` matching to prove the library rejects unsupported usage.

## Dependencies
- Direct includes: <numbers>.
- DejaGNU directives: // { dg-do compile { target c++20 } }, // { dg-prune-output "no type named 'type' in" }.

## Integration Points
- Its main integration point is the DejaGNU-driven libstdc++ testsuite itself: the file probes a standard header contract and relies on the harness to classify pass or fail.

## Risks
- Negative tests are brittle against compiler diagnostic wording, source-location movement, and implementation-specific error cascades.
- Compile-only coverage confirms declaration shape and basic constant-expression behavior, but it cannot detect runtime semantic drift.

## Test/Build Signals
- Primary DejaGNU mode: `compile`.
- Directive summary: // { dg-do compile { target c++20 } }, // { dg-prune-output "no type named 'type' in" }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `2` expected diagnostic markers.
- Named functions present: test01, test02.
