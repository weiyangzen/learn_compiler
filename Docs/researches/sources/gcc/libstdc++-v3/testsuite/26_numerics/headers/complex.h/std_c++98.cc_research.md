# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/complex.h/std_c++98.cc

## Purpose
- This file is a libstdc++ testsuite case for `<complex.h>` compatibility header coverage. It validates the compatibility header in C++98 mode.

## Important APIs/Data Structures
- Primary headers under test: <complex.h>.
- Local support types used to probe the API surface: complex.

## Control Flow
- The file is structurally simple and mostly exercises declarations at translation-unit scope; compilation or execution success is the primary control-flow signal.

## Dependencies
- Direct includes: <complex.h>.
- DejaGNU directives: // { dg-do compile { target c++98_only } }, // { dg-add-options strict_std }, // { dg-add-options no_pch }.
- Compile-time macro gates visible in the file: complex, _GLIBCXX_HAVE_COMPLEX_H.

## Integration Points
- Its main integration point is the DejaGNU-driven libstdc++ testsuite itself: the file probes a standard header contract and relies on the harness to classify pass or fail.

## Risks
- Compile-only coverage confirms declaration shape and basic constant-expression behavior, but it cannot detect runtime semantic drift.

## Test/Build Signals
- Primary DejaGNU mode: `compile`.
- Directive summary: // { dg-do compile { target c++98_only } }, // { dg-add-options strict_std }, // { dg-add-options no_pch }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
