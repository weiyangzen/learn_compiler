# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/headers/cstdlib/functions_std.cc

## Purpose
- This file is a libstdc++ testsuite case for `<cstdlib>` numeric surface coverage. It checks that the standard namespace declares the expected overload set for the header revision under test.

## Important APIs/Data Structures
- Primary headers under test: <cstdlib>.
- Key standard-library symbols exercised: std::abs, std::div, std::labs, std::ldiv, std::srand, std::rand.

## Control Flow
- The file is structurally simple and mostly exercises declarations at translation-unit scope; compilation or execution success is the primary control-flow signal.

## Dependencies
- Direct includes: <cstdlib>.
- DejaGNU directives: // { dg-do compile }, // { dg-require-effective-target hosted }.

## Integration Points
- Is explicitly restricted to hosted builds, which reflects that the tested header surface is not required or not fully meaningful in freestanding mode.

## Risks
- Compile-only coverage confirms declaration shape and basic constant-expression behavior, but it cannot detect runtime semantic drift.

## Test/Build Signals
- Primary DejaGNU mode: `compile`.
- Directive summary: // { dg-do compile }, // { dg-require-effective-target hosted }.
- Assertion surface: `0` VERIFY calls, `0` static assertions, `0` EXPECT-style checks, `0` expected diagnostic markers.
