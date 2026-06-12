# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/hypergeometric_distribution/operators/equal.cc

## Purpose
This runtime file checks equality semantics for `__gnu_cxx::hypergeometric_distribution`, ensuring equivalent distribution objects compare equal.

## Important APIs/Data Structures
- `__gnu_cxx::hypergeometric_distribution`
- `operator==`

## Control Flow
The test constructs matching distribution instances and uses `VERIFY` on `operator==` to confirm that equivalent parameters and state produce equality.

## Dependencies
- `ext/random`
- `testsuite_hooks.h`

## Integration Points
This follows the shared operator-test pattern used across libstdc++ extension random distributions, so failures usually indicate a contract regression in comparisons, streaming, or sampling hooks for `hypergeometric_distribution`.

## Risks
Operator tests are narrow by design. They do not prove full statistical correctness or cross-version formatting stability beyond the exercised path.

## Test/Build Signals
Runtime success comes from the `VERIFY` checks or random-helper validation passing. `dg-do` directives determine whether the file is compile-only or executable. DejaGNU directives present include: { dg-do run { target c++11 } }; { dg-require-cstdint "" }.
