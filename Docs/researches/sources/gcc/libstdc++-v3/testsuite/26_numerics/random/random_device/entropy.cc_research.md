# Research: sources/gcc/libstdc++-v3/testsuite/26_numerics/random/random_device/entropy.cc

## Purpose
- This run-time test exercises `std::random_device` in the way encoded by `sources/gcc/libstdc++-v3/testsuite/26_numerics/random/random_device/entropy.cc`. Its goal is to preserve one narrow, standard-facing behavior inside libstdc++'s random implementation.

## Important APIs/Data Structures
- `std::random_device` is the primary type under test.
- Nested standard types referenced: `result_type`.
- Key member calls exercised: `entropy()`, `random_device_available()`, `random_device()`.
- Harness helpers: `VERIFY` assertions from `testsuite_hooks.h`, random-test helpers from `testsuite_random.h`.

## Control Flow
- `main` delegates to `test01` to keep the test logic isolated.
- Observed runtime assertions include: `std::random_device(token).entropy() == 0.0`; `entropy >= 0.0`; `entropy <= max`.

## Dependencies
- Headers: `<random>`, `<limits>`, `<testsuite_hooks.h>`, `<testsuite_random.h>`.
- DejaGNU directives shape execution: `{ dg-do run { target c++11 } }`.

## Integration Points
- It integrates with the libstdc++ testsuite harness through `VERIFY`, so failures report as standard DejaGNU runtime errors.
- It also relies on random-specific helper utilities supplied by the testsuite, rather than reimplementing probability checks inline.
- For `std::random_device`, the file negotiates with backend availability helpers so the same test can run across multiple entropy providers.

## Risks
- `std::random_device` behavior is environment-sensitive, so the tests are necessarily guarded and cannot prove uniform behavior across all backends.

## Test/Build Signals
- primary mode: `run`, language target: `C++11`.
- Concrete signal sources: 5 `VERIFY` checks.
