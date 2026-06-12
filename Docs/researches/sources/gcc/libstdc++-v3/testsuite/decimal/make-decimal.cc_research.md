# Research: sources/gcc/libstdc++-v3/testsuite/decimal/make-decimal.cc

## Purpose
- Exercises the decimal factory helpers and checks that `make_decimal*` style creation preserves the encoded sign, coefficient, and exponent intent.

## Important APIs/Data Structures
- Decimal types under test: decimal32, decimal64, decimal128
- Test entry points: make_decimal_32, make_decimal_64, make_decimal_128, main
- Harness macro: `VERIFY` from `<testsuite_hooks.h>` is used for observable result checks

## Control Flow
- `main` drives the scenario by calling make_decimal_32, make_decimal_64, make_decimal_128 in sequence.

## Dependencies
- Direct includes: <decimal/decimal>, <cstring>, <testsuite_hooks.h>
- DejaGnu directives: // { dg-require-effective-target dfprt }; // { dg-options "-Wno-pedantic" }
- Target dependency: the file only matters on platforms advertising decimal floating-point support through `dfp` or `dfprt`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- This file exercises the `<decimal/decimal>` extension surface and therefore acts as a conformance/regression gate for the libstdc++ decimal TR implementation.

## Risks
- Coverage is target-limited because decimal TR support is not universal; unsupported builders simply skip these tests.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-require-effective-target dfprt }; // { dg-options "-Wno-pedantic" }
