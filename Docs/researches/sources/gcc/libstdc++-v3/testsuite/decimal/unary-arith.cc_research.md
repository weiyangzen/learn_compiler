# Research: sources/gcc/libstdc++-v3/testsuite/decimal/unary-arith.cc

## Purpose
- Checks unary plus and unary minus on decimal objects, including sign-flip behavior across `decimal32`, `decimal64`, and `decimal128`.

## Important APIs/Data Structures
- Decimal types under test: decimal32, decimal64, decimal128
- Test entry points: unary_plus_32, unary_minus_32, unary_plus_64, unary_minus_64, unary_plus_128, unary_minus_128, main
- Harness macro: `VERIFY` from `<testsuite_hooks.h>` is used for observable result checks

## Control Flow
- `main` drives the scenario by calling unary_plus_32, unary_minus_32, unary_plus_64, unary_minus_64, unary_plus_128, unary_minus_128 in sequence.

## Dependencies
- Direct includes: <decimal/decimal>, <testsuite_hooks.h>
- DejaGnu directives: // { dg-require-effective-target dfprt }
- Target dependency: the file only matters on platforms advertising decimal floating-point support through `dfp` or `dfprt`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- This file exercises the `<decimal/decimal>` extension surface and therefore acts as a conformance/regression gate for the libstdc++ decimal TR implementation.

## Risks
- Coverage is target-limited because decimal TR support is not universal; unsupported builders simply skip these tests.

## Test/Build Signals
- Primary harness mode: `run`.
- Build/target gates: // { dg-require-effective-target dfprt }
