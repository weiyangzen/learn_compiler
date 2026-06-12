# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/ctgmath/complex.h.cc

## Purpose
- This file is a libstdc++ testsuite case for `<ctgmath>` complex overload coverage. It acts as a focused regression or conformance slice for this facility.

## Important APIs/Data Structures
- Primary headers under test: <tgmath.h>.
- Key standard-library symbols exercised: std::complex.

## Control Flow
- There is no successful runtime path by design. The file injects invalid expressions or declarations and relies on DejaGNU `dg-error` matching to prove the library rejects unsupported usage.

## Dependencies
- Direct includes: <tgmath.h>.
- DejaGNU directives: // { dg-options "-D_GLIBCXX_USE_DEPRECATED=0 -Wdeprecated" }, // { dg-do compile }, // { dg-bogus "deprecated" "C++17 deprecated <ctgmath> but not <tgmath.h>" }.
- Compile-time macro gates visible in the file: __cplusplus.

## Integration Points
- Its main integration point is the DejaGNU-driven libstdc++ testsuite itself: the file probes a standard header contract and relies on the harness to classify pass or fail.

## Risks
- Negative tests are brittle against compiler diagnostic wording, source-location movement, and implementation-specific error cascades.
- Compile-only coverage confirms declaration shape and basic constant-expression behavior, but it cannot detect runtime semantic drift.

## Test/Build Signals
- Primary DejaGNU mode: `compile`.
- Directive summary: // { dg-options "-D_GLIBCXX_USE_DEPRECATED=0 -Wdeprecated" }, // { dg-do compile }, // { dg-bogus "deprecated" "C++17 deprecated <ctgmath> but not <tgmath.h>" }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `1` expected diagnostic markers.
