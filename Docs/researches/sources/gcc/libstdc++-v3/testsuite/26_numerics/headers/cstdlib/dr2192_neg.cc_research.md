# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/cstdlib/dr2192_neg.cc

## Purpose
- This file is a libstdc++ testsuite case for `<cstdlib>` numeric surface coverage. It encodes the negative side of LWG 2192 by proving unavailable overloads stay unavailable.

## Important APIs/Data Structures
- Primary headers under test: <cstdlib>.
- Key standard-library symbols exercised: std::abs.

## Control Flow
- There is no successful runtime path by design. The file injects invalid expressions or declarations and relies on DejaGNU `dg-error` matching to prove the library rejects unsupported usage.

## Dependencies
- Direct includes: <cstdlib>.
- DejaGNU directives: // { dg-do compile { target c++11 } }, // { dg-require-effective-target hosted }.

## Integration Points
- Is explicitly restricted to hosted builds, which reflects that the tested header surface is not required or not fully meaningful in freestanding mode.

## Risks
- Negative tests are brittle against compiler diagnostic wording, source-location movement, and implementation-specific error cascades.
- Compile-only coverage confirms declaration shape and basic constant-expression behavior, but it cannot detect runtime semantic drift.

## Test/Build Signals
- Primary DejaGNU mode: `compile`.
- Directive summary: // { dg-do compile { target c++11 } }, // { dg-require-effective-target hosted }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `3` expected diagnostic markers.
- Named functions present: test.
