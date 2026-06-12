# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_rng.h

## Purpose
Defines a lightweight TR1-based random generator wrapper for GNU PBDS tests, offering seeded reproducible integer and probability generation.

## Important APIs/data structures
- `__gnu_pbds::test::twister_rand_gen`.
- Methods: constructor with time-based default seed, `init(unsigned)`, `get_time_determined_seed()`, `get_unsigned_long(min, max)`, `get_prob()`.
- Internal generator type alias `base_generator_t = std::tr1::mt19937`.

## Control flow
- Construction or `init` seeds the underlying Mersenne Twister.
- `get_prob()` normalizes the raw generator output to `[0, 1]` and asserts the result lies in range.
- `get_unsigned_long` scales `get_prob()` into the requested inclusive integer interval and validates the result with debug assertions.

## Dependencies
- `<ctime>`, `<climits>`, `<debug/debug.h>`, `<tr1/random>`.

## Integration points
- Lives under `__gnu_pbds::test`, so it is meant for policy-based data structure tests rather than the core libstdc++ namespace.
- Provides a simple uniform source for fuzzing PBDS operations.

## Risks
- Uses floating-point scaling from a normalized probability, which can introduce minor bias compared to integer-distribution approaches.
- TR1 dependency marks it as legacy infrastructure.
- Debug assertions are only active in debug-enabled builds.

## Test/build signals
- Header-only runtime helper.
- Time-based default seeding means reproducibility requires callers to override or log seeds explicitly.
