# Research: sources/linux/crypto/jitterentropy.c

## Purpose
- Contains the standalone jitterentropy entropy-collection engine used by the kernel wrapper.
- It implements oversampling, memory-access noise, SHA3-based conditioning, SP800-90B adaptive proportion and repetition count tests, initialization checks, and byte extraction from the entropy pool.

## Important APIs/Data Structures
- The critical data structure is `struct rand_data`, which tracks the SHA3 pool, previous timing deltas, oversampling policy, memory noise buffer, APT/RCT counters, and health-failure flags.
- Public entry points are `jent_read_entropy()`, `jent_entropy_collector_alloc()`, `jent_entropy_collector_free()`, and `jent_entropy_init()`, with the rest of the file providing the internal measurement and health-test pipeline.

## Control Flow
- Initialization allocates and seeds a collector, resets health-test state, runs at least 1024 measurement cycles to verify timer availability/resolution/monotonicity, and reports specific `JENT_E*` failure codes if the platform cannot support the collector.
- At runtime, `jent_read_entropy()` repeatedly calls `jent_gen_entropy()`, which loops over `jent_measure_jitter()` until enough deltas have been conditioned into the SHA3 pool; each measurement invokes memory noise, records a timestamp delta, feeds APT/RCT/stuck tests, hashes the timing data into the pool, and then emits up to 32 bytes from `jent_read_random_block()` per iteration.

## Dependencies
- Depends on kernel config values for memory noise sizing, FIPS mode state for enabling health failures, and helper callbacks defined in `jitterentropy-kcapi.c` for allocation, timestamps, and SHA3 pool operations.
- The file must be compiled without optimization, enforced by `#ifdef __OPTIMIZE__ #error`, because the measurement logic depends on predictable unoptimized execution characteristics.

## Integration Points
- It is designed as a standalone engine reused by the kernel RNG wrapper; all external interactions are through the small helper ABI in `jitterentropy.h` and the collector lifecycle functions.
- Health-test status values deliberately use a compact internal convention (`-1`, `-2`, `-3` or `JENT_E*`) that the wrapper translates into kernel RNG semantics and FIPS behavior.

## Risks
- The collector is extremely environment-sensitive: compiler optimizations, timer regressions, or platform cache/memory changes can make initialization fail or trip health tests even though the code still builds correctly.
- The error-handling model distinguishes intermittent and permanent failures, and a mistaken health-test reset or state leak could either mask entropy-source failure or promote temporary noise issues into permanent shutdown conditions.

## Test/Build Signals
- Build signals include the required `-O0` compilation and successful linkage against the helper functions declared in `jitterentropy.h`.
- Runtime signals are initialization success, absence of APT/RCT failures under FIPS mode, and stable byte generation through `jent_read_entropy()` without repeated collector resets.
