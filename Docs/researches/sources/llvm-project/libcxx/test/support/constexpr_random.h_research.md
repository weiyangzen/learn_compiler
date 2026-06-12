# Research: sources/llvm-project/libcxx/test/support/constexpr_random.h

## Purpose
Provides constexpr-capable random utilities mirroring selected standard-library random components so tests can exercise random-dependent algorithms during constant evaluation.

## Important APIs/data structures
`support::detail` contains integer-type validation, URNG validation, `meta_log2`, `countl_zero`, and `independent_bits_engine`. `support::uniform_int_distribution<IntType>` models the standard distribution with nested `param_type`. `simple_random_generator` is a deterministic linear congruential generator. `support::shuffle` implements a constexpr-friendly shuffle for random access iterators.

## Control flow
`uniform_int_distribution::operator()` validates the URNG, computes the unsigned range, uses `independent_bits_engine` to generate enough random bits, rejects out-of-range samples, and offsets by `a`. `shuffle` iterates across the range, drawing a bounded index and swapping when nonzero.

## Dependencies
Uses integer limits, type traits, iterators, utility headers, compiler builtins or MSVC fallback logic, optional 128-bit support, and `test_macros.h`.

## Integration points
Used by algorithms tests that need deterministic randomization both at runtime and compile time without depending on the standard `<random>` implementation under test.

## Risks
The implementation intentionally duplicates standard algorithms, so defects here can mask or mimic library bugs. UBSan unsigned overflow checks are suppressed in one distribution path where wraparound is expected.

## Test/build signals
Static assertions enforce supported integer and URNG types. Deterministic output from `simple_random_generator` and constexpr compilation are the main validation signals.
