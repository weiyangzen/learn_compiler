# Research: sources/gcc/libstdc++-v3/testsuite/decimal/compound-assignment-memfunc.cc

## Purpose
- Validates decimal compound assignment using the member-function spellings, ensuring add/subtract/multiply/divide updates are accepted and produce the expected numeric results.

## Important APIs/Data Structures
- Decimal types under test: decimal32, decimal64, decimal128
- Test entry points: compound_assignment_add_32, compound_assignment_subtract_32, compound_assignment_multiply_32, compound_assignment_divide_32, compound_assignment_add_64, compound_assignment_subtract_64, compound_assignment_multiply_64, compound_assignment_divide_64, compound_assignment_add_128, compound_assignment_subtract_128
- Harness macro: `VERIFY` from `<testsuite_hooks.h>` is used for observable result checks

## Control Flow
- `main` drives the scenario by calling compound_assignment_add_32, compound_assignment_subtract_32, compound_assignment_multiply_32, compound_assignment_divide_32, compound_assignment_add_64, compound_assignment_subtract_64, compound_assignment_multiply_64, compound_assignment_divide_64, compound_assignment_add_128, compound_assignment_subtract_128 in sequence.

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
