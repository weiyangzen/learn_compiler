# Research: sources/gcc/libstdc++-v3/testsuite/decimal/binary-arith.cc

## Purpose
- Exercises binary arithmetic between decimal floating-point types and integral operands, checking that `decimal32`, `decimal64`, and `decimal128` preserve the expected mixed-mode results.

## Important APIs/Data Structures
- Decimal types under test: decimal32, decimal64, decimal128
- Test entry points: binary_add_32, binary_subtract_32, binary_multiply_32, binary_divide_32, binary_add_64, binary_subtract_64, binary_multiply_64, binary_divide_64, binary_add_128, binary_subtract_128
- Harness macro: `VERIFY` from `<testsuite_hooks.h>` is used for observable result checks

## Control Flow
- `main` drives the scenario by calling binary_add_32, binary_subtract_32, binary_multiply_32, binary_divide_32, binary_add_64, binary_subtract_64, binary_multiply_64, binary_divide_64, binary_add_128, binary_subtract_128 in sequence.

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
