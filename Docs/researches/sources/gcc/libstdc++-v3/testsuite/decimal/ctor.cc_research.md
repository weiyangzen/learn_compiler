# Research: sources/gcc/libstdc++-v3/testsuite/decimal/ctor.cc

## Purpose
- Covers decimal constructors and initialization forms, including width-specific construction behavior guarded by decimal floating-point support.

## Important APIs/Data Structures
- Decimal types under test: decimal32, decimal64, decimal128
- Test entry points: ctor_32, ctor_64, ctor_128, main
- Harness macro: `VERIFY` from `<testsuite_hooks.h>` is used for observable result checks

## Control Flow
- Control flow stops at compilation: the translation unit is accepted only if overload resolution, constraints, and diagnostics match the intended contract.

## Dependencies
- Direct includes: <decimal/decimal>, <cstring>, <testsuite_hooks.h>
- DejaGnu directives: // { dg-require-effective-target dfp }; // { dg-options "-Wno-pedantic" }
- Target dependency: the file only matters on platforms advertising decimal floating-point support through `dfp` or `dfprt`.

## Integration Points
- Integrated through the libstdc++ DejaGnu testsuite: directives in the source decide whether the file is compiled, run, or only preprocessed.
- This file exercises the `<decimal/decimal>` extension surface and therefore acts as a conformance/regression gate for the libstdc++ decimal TR implementation.

## Risks
- Coverage is target-limited because decimal TR support is not universal; unsupported builders simply skip these tests.

## Test/Build Signals
- Primary harness mode: `compile`.
- Build/target gates: // { dg-require-effective-target dfp }; // { dg-options "-Wno-pedantic" }
