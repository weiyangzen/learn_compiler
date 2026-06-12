# Research: sources/gcc/libstdc++-v3/testsuite/ext/random/hypergeometric_distribution/operators/values.cc

## Purpose
This runtime file checks sampled values from `__gnu_cxx::hypergeometric_distribution` against the expected discrete distribution.

## Important APIs/Data Structures
- `__gnu_cxx::hypergeometric_distribution`
- `std::bind`
- `std::mt19937`
- `__gnu_test::testDiscreteDist`

## Control Flow
The test binds the distribution to a deterministic engine and forwards the callable to a testsuite helper that compares observed frequencies against a closed-form distribution function.

## Dependencies
- `ext/random`
- `testsuite_random.h`

## Integration Points
This follows the shared operator-test pattern used across libstdc++ extension random distributions, so failures usually indicate a contract regression in comparisons, streaming, or sampling hooks for `hypergeometric_distribution`.

## Risks
Operator tests are narrow by design. They do not prove full statistical correctness or cross-version formatting stability beyond the exercised path.

## Test/Build Signals
Runtime success comes from the `VERIFY` checks or random-helper validation passing. `dg-do` directives determine whether the file is compile-only or executable. DejaGNU directives present include: { dg-do run { target c++11 } }; { dg-require-cstdint "" }; { dg-require-cmath "" }.
