# Research: sources/gcc/libstdc++-v3/include/tr1/random.h

## Purpose
This internal TR1 header implements the library’s random-number engines, adaptors, and probability distributions that back `<tr1/random>`.

## Important APIs/data structures
- `__detail::_Adaptor<_Engine, _Distribution>`: normalizes engine output into a distribution input domain.
- `variate_generator<_Engine, _Dist>`: pairs an engine with a distribution and forwards generation through `operator()`.
- Engine classes visible in this file include `linear_congruential`, `mersenne_twister`, `subtract_with_carry`, `subtract_with_carry_01`, `discard_block`, `xor_combine`, and `random_device`.
- Distribution classes in the visible portion include `uniform_int`, `bernoulli_distribution`, `geometric_distribution`, `poisson_distribution`, `binomial_distribution`, `uniform_real`, `exponential_distribution`, `normal_distribution`, and `gamma_distribution`.
- Engine state examples: `_M_x`, `_M_p`, `_M_carry`, `_M_npows`, `_M_n`, `_M_b1`, `_M_b2`, `_M_max`.

## Control flow
- `_Adaptor::operator()()` dispatches among integer/integer, float/float, integer/float, and float/integer conversion paths using compile-time type traits.
- `variate_generator::operator()()` simply calls the stored distribution with the adapted engine; the overload taking a parameter forwards that extra argument to the distribution.
- Engines expose `seed`, `min`, `max`, and `operator()`, with control flow depending on each algorithm’s internal state machine.
- Composite engines such as `discard_block` and `xor_combine` wrap one or two base engines and transform or combine their outputs.
- `random_device` either reads bytes from a token-named file using `std::fopen`/`std::fread` or falls back to an internal `mt19937` seeded from a parsed token.
- Several distributions precompute helper constants in `_M_initialize()` and reuse stored state across calls, for example `normal_distribution` caching a saved variate.

## Dependencies
- Uses type traits, numeric limits, debug assertions, streams, strings, file I/O, and standard math functions.
- `random_device` depends on C stdio and runtime error throwing.
- Many classes rely on compile-time concept checks and GNU TR1 support macros.

## Integration points
- This file is the implementation body behind the public `<tr1/random>` header.
- `variate_generator` binds arbitrary engines and distributions together using the shared engine/distribution conventions established in the same file.
- `random_device` can integrate with system entropy sources through its token string.

## Risks
- The header is large and algorithm-dense, so subtle state or numeric bugs can affect determinism, distribution correctness, or ABI.
- `random_device` has configuration-dependent behavior: entropy file access can fail, and fallback seeding depends on token parsing.
- Distribution preconditions are enforced with debug assertions, so invalid parameters may surface differently between debug and release builds.

## Test/build signals
- Rich use of concept checks, assertions, and stream operators indicates both compile-time and behavioral test coverage are important.
- Presence of deterministic engines plus serializable distributions suggests regression tests can validate exact sequences and round-trips.
- No build rules appear here; the header is validated transitively by `<tr1/random>` consumers and libstdc++ tests.
