# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/cmath/special_functions_global.cc

## Purpose
- This file is a libstdc++ testsuite case for `<cmath>` header coverage. It ensures special math functions do not leak into the global namespace when the opt-in macro disables them.

## Important APIs/Data Structures
- Primary headers under test: <math.h>.
- Local support types used to probe the API surface: R.

## Control Flow
- The core work sits in helper functions (test01). In this mode the compiler or linker outcome is the real signal rather than sustained runtime behavior.

## Dependencies
- Direct includes: <math.h>.
- DejaGNU directives: // { dg-do compile { target c++17 } }.
- Compile-time macro gates visible in the file: __STDCPP_WANT_MATH_SPEC_FUNCS__.

## Integration Points
- Its main integration point is the DejaGNU-driven libstdc++ testsuite itself: the file probes a standard header contract and relies on the harness to classify pass or fail.

## Risks
- Compile-only coverage confirms declaration shape and basic constant-expression behavior, but it cannot detect runtime semantic drift.

## Test/Build Signals
- Primary DejaGNU mode: `compile`.
- Directive summary: // { dg-do compile { target c++17 } }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
- Named functions present: test01.
