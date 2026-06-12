# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/hypergeometric_distribution/operators/inequal.cc

## Purpose
This runtime file checks inequality semantics for `__gnu_cxx::hypergeometric_distribution`, ensuring distinct distribution objects do not compare equal.

## Important APIs/Data Structures
- `__gnu_cxx::hypergeometric_distribution`
- `operator!=`
- `operator==`

## Control Flow
The test constructs differing distribution instances and uses `VERIFY` to confirm the comparison operators distinguish them.

## Dependencies
- `ext/random`
- `testsuite_hooks.h`

## Integration Points
This follows the shared operator-test pattern used across libstdc++ extension random distributions, so failures usually indicate a contract regression in comparisons, streaming, or sampling hooks for `hypergeometric_distribution`.

## Risks
Operator tests are narrow by design. They do not prove full statistical correctness or cross-version formatting stability beyond the exercised path.

## Test/Build Signals
Runtime success comes from the `VERIFY` checks or random-helper validation passing. `dg-do` directives determine whether the file is compile-only or executable. DejaGNU directives present include: { dg-do run { target c++11 } }; { dg-require-cstdint "" }.
