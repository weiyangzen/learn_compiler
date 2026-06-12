# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/complex/synopsis.cc

## Purpose
- This file is a libstdc++ testsuite case for `<complex>` synopsis coverage. It mirrors the standard synopsis declarations so compilation fails if libstdc++ drifts from the required surface.

## Important APIs/Data Structures
- Primary headers under test: <complex>.

## Control Flow
- The file is structurally simple and mostly exercises declarations at translation-unit scope; compilation or execution success is the primary control-flow signal.

## Dependencies
- Direct includes: <complex>.
- DejaGNU directives: // { dg-do compile }, // { dg-require-normal-namespace "" }.

## Integration Points
- Its main integration point is the DejaGNU-driven libstdc++ testsuite itself: the file probes a standard header contract and relies on the harness to classify pass or fail.

## Risks
- Compile-only coverage confirms declaration shape and basic constant-expression behavior, but it cannot detect runtime semantic drift.

## Test/Build Signals
- Primary DejaGNU mode: `compile`.
- Directive summary: // { dg-do compile }, // { dg-require-normal-namespace "" }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
