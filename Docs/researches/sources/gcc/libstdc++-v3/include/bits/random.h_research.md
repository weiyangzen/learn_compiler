# Research: sources/gcc/libstdc++-v3/include/bits/random.h

## Purpose
This internal `<random>` implementation header provides most of libstdc++’s random-number facility above `uniform_int_distribution`, which is split into a separate header. It declares the engine families, predefined engine typedefs, `random_device`, the standard probability distributions, `seed_seq`, and the internal helper machinery needed to adapt uniform random bit generators into those APIs.

## Important APIs/data structures
- Front-door utility:
  - `generate_canonical<_RealType, __bits>(urng)` converts integral URNG output into a floating-point value in `[0, 1)`.
- `namespace std::__detail` helper layer:
  - `__rand_uint128`, a software 128-bit integer fallback used when native `__int128` is unavailable.
  - seed-sequence detection helpers such as `_If_seed_seq_for`.
  - URNG adaptation helpers used by floating and Bernoulli-style distributions.
- Engine classes:
  - `linear_congruential_engine`
  - `mersenne_twister_engine`
  - `subtract_with_carry_engine`
  - `discard_block_engine`
  - `independent_bits_engine`
  - `shuffle_order_engine`
  - `philox_engine` when `__glibcxx_philox_engine` is enabled
- Predefined engine aliases:
  - `minstd_rand0`, `minstd_rand`
  - `mt19937`, `mt19937_64`
  - `ranlux24_base`, `ranlux48_base`, `ranlux24`, `ranlux48`
  - `knuth_b`, `default_random_engine`
  - `philox4x32`, `philox4x64` under the Philox feature macro
- Entropy source wrapper:
  - `class random_device`, with a union-backed implementation that can hold platform state or an `mt19937` fallback.
- Distribution classes declared in this header:
  - `uniform_real_distribution`
  - `normal_distribution`
  - `lognormal_distribution`
  - `gamma_distribution`
  - `chi_squared_distribution`
  - `cauchy_distribution`
  - `fisher_f_distribution`
  - `student_t_distribution`
  - `bernoulli_distribution`
  - `binomial_distribution`
  - `geometric_distribution`
  - `negative_binomial_distribution`
  - `poisson_distribution`
  - `exponential_distribution`
  - `weibull_distribution`
  - `extreme_value_distribution`
  - `discrete_distribution`
  - `piecewise_constant_distribution`
  - `piecewise_linear_distribution`
- Common distribution shape:
  - nested `param_type` for parameter packs
  - `operator()(urng[, param])` generation entry points
  - `reset`, `min`, `max`, stream insertion/extraction, and bulk `__generate` helpers
- Utility class:
  - `seed_seq`, storing seed material in `std::vector<uint_least32_t>` and exposing `generate`, `size`, and `param`.

## Control flow
- The header starts by declaring `generate_canonical`, then enters `std::__detail` for low-level arithmetic and trait helpers. These helpers normalize URNG output, emulate wide arithmetic if needed, and constrain seed-sequence constructors and `seed` overloads.
- Engine control flow follows a common pattern:
  - constructors either take a default seed, explicit seed value, or validated seed-sequence object;
  - `seed(...)` resets internal state arrays/counters;
  - `operator()()` advances state and returns the next value;
  - `discard(n)` repeatedly advances without exposing values;
  - stream operators serialize or reconstruct internal state.
- Individual engine families differ in how state advances:
  - `linear_congruential_engine` updates a single state word through modular arithmetic.
  - `mersenne_twister_engine` maintains a large state array and periodically refreshes it through `_M_gen_rand()`.
  - `subtract_with_carry_engine` keeps a ring-buffer-style state and carry bit.
  - adaptor engines such as `discard_block_engine`, `independent_bits_engine`, and `shuffle_order_engine` delegate seeding and base generation to an underlying engine, then post-process the stream.
  - `philox_engine` is counter-based: `operator()()` calls `_M_transition()`, which uses `_M_philox()` rounds over counter and key arrays instead of mutating a classic recurrence state.
- `random_device` routes construction through `_M_init`, then `operator()()` delegates to `_M_getval()` and `entropy()` to `_M_getentropy()`. Its private implementation is platform-dependent and can fall back to PRNG-backed behavior.
- Distribution control flow is parameter-object centric:
  - constructors initialize a `param_type`,
  - `operator()(urng)` forwards to `operator()(urng, _M_param)`,
  - some distributions are stateless after parameters (`uniform_real_distribution`, `bernoulli_distribution`, `exponential_distribution`),
  - others cache helper state such as a saved normal sample (`normal_distribution`) or embedded helper distributions like `normal_distribution` inside `gamma_distribution`, `binomial_distribution`, and `poisson_distribution`.
- Bulk generation APIs `__generate` forward to private `__generate_impl` routines, allowing vectorized or specialized filling paths without changing the public interface.
- The header ends with `seed_seq`, whose `generate` function spreads stored seed words across a caller-provided output range and whose `param` function copies the retained seed material back out.

## Dependencies
- Direct includes:
  - `<vector>`
  - `<bits/ios_base.h>`
  - `<bits/uniform_int_dist.h>`
- Visible standard-library dependencies from declarations:
  - `<limits>`-style numeric traits via `std::numeric_limits`
  - stream types `basic_istream` and `basic_ostream`
  - container/value types such as `std::array`, `std::string`, `std::initializer_list`
  - math functions such as `std::exp` and `std::log`
  - algorithms like `std::equal` and `std::copy`
- Configuration and compiler dependencies:
  - feature-test and libstdc++ macros such as `__glibcxx_philox_engine`, `_GLIBCXX_USE_C99_MATH_FUNCS`, `_GLIBCXX_USE_RANDOM_TR1`, and three-way-comparison gates
  - GCC builtins used by `__rand_uint128` for overflow-aware arithmetic

## Integration points
- Public `<random>` depends on this header for almost the full standard random facility.
- `uniform_int_distribution` and the `uniform_random_bit_generator` concept are split into `<bits/uniform_int_dist.h>`, so this file integrates tightly with that lower layer rather than redefining it.
- Engines and distributions compose heavily:
  - distributions accept any URNG meeting the expected interface,
  - adaptor engines wrap other engine types,
  - several higher-level distributions internally reuse `normal_distribution` or `gamma_distribution`.
- Serialization operators integrate engine/distribution state with iostreams and locale-sensitive formatted I/O.
- `seed_seq` is the interoperability point between external seed material and engines offering seed-sequence constructors or `seed(_Sseq&)`.

## Risks
- This is an ABI-sensitive declaration hub for many standard-library types; layout changes to engine state, distribution members, or `random_device`’s union can break binary compatibility.
- Numerical correctness depends on subtle algorithm choices and parameter invariants. Many classes use `static_assert` or `__glibcxx_assert`, but failures in transition math, cached-state handling, or seed normalization would bias output rather than fail loudly.
- Behavior varies materially with configuration:
  - native `__int128` versus `__rand_uint128` fallback,
  - C99 math support affecting distribution implementations and equality state,
  - Philox availability,
  - pre-C++20 inequality shims versus defaulted comparisons.
- `random_device` abstracts platform entropy behind private hooks, so its nondeterminism, failure modes, and entropy quality cannot be validated from this header alone.
- The file mixes fully inline behavior with declarations whose definitions live elsewhere, so reading this header gives interface shape and some algorithms but not the complete implementation of every distribution or seeding path.

## Test/build signals
- The header contains many compile-time guards and assertions:
  - engine templates validate unsigned result types and template parameter bounds with `static_assert`,
  - distribution templates validate integral vs floating-point result categories,
  - some parameter objects enforce runtime preconditions through `__glibcxx_assert`.
- Multiple standard-version and library-configuration branches are visible:
  - defaulted equality versus explicit `operator!=` shims,
  - optional Philox support,
  - optional C99-math-optimized paths.
- `constexpr`, `noexcept`, and fixed `min`/`max` declarations signal intended determinism and compile-time inspectability for engine/distribution traits.
- Stream operators, `discard`, bulk `__generate`, and `seed_seq::generate` are all obvious test surfaces; meaningful validation requires statistical behavior tests, serialization round-trips, and configuration-matrix builds rather than only syntax-level compilation.
