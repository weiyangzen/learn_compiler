# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/hypergeometric_distribution/operators/serialize.cc

## Purpose
This runtime file checks stream serialization support for `__gnu_cxx::hypergeometric_distribution` by round-tripping distribution state through `std::stringstream`.

## Important APIs/Data Structures
- `__gnu_cxx::hypergeometric_distribution`
- `operator<<`
- `operator>>`
- `std::stringstream`

## Control Flow
The test constructs a distribution, may advance it using a random engine to perturb state, serializes it into a string stream, deserializes into a second object, and verifies equality.

## Dependencies
- `ext/random`
- `sstream`
- `testsuite_hooks.h`

## Integration Points
This follows the shared operator-test pattern used across libstdc++ extension random distributions, so failures usually indicate a contract regression in comparisons, streaming, or sampling hooks for `hypergeometric_distribution`.

## Risks
Operator tests are narrow by design. They do not prove full statistical correctness or cross-version formatting stability beyond the exercised path.

## Test/Build Signals
Runtime success comes from the `VERIFY` checks or random-helper validation passing. `dg-do` directives determine whether the file is compile-only or executable. DejaGNU directives present include: { dg-do run { target c++11 } }; { dg-require-cstdint "" }.
