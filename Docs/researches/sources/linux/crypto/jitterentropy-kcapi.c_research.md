# Research: sources/linux/crypto/jitterentropy-kcapi.c

## Purpose
- Bridges the standalone jitterentropy collector into the Linux kernel crypto RNG API and supplies kernel-specific helper functions used by the standalone core.
- It owns transform lifecycle, timestamp acquisition, SHA3-based conditioning helpers, and the policy for turning collector health-test results into crypto RNG return codes or FIPS panics.

## Important APIs/Data Structures
- Exports allocation/time/hash helpers for the standalone engine: `jent_kvzalloc()`, `jent_kvzfree()`, `jent_zalloc()`, `jent_zfree()`, `jent_get_nstime()`, `jent_hash_time()`, and `jent_read_random_block()`.
- The crypto-facing pieces are `struct jitterentropy`, `jent_kcapi_init()`, `jent_kcapi_random()`, `jent_kcapi_cleanup()`, and the registered `struct rng_alg jent_alg` named `jitterentropy_rng`.

## Control Flow
- Module init initializes the optional testing interface, self-checks the host by running `jent_entropy_init()` against a temporary SHA3 pool, and registers the RNG algorithm unless the platform fails the jitter requirements.
- Per-transform init seeds a SHA3-256 pool and allocates a `struct rand_data` collector; random generation then locks the transform, calls `jent_read_entropy()`, and maps the collector's `-1/-2/-3` status space into `-EINVAL`, `-EAGAIN`, or a permanent FIPS panic / `-EFAULT` path.

## Dependencies
- Depends on the standalone collector in `jitterentropy.c`, the local declarations in `jitterentropy.h`, SHA3 helpers, the internal RNG API, and FIPS policy state from `<linux/fips.h>`.
- Timestamp collection prefers `random_get_entropy()` and falls back to `ktime_get_ns()`, so platform timer quality and architecture entropy hooks directly affect whether the module can initialize.

## Integration Points
- Registers as a standard crypto RNG algorithm, making the jitterentropy collector available through `crypto_alloc_rng("jitterentropy_rng", ...)` like any other kernel RNG primitive.
- It also integrates with the debug/test sidecar by calling `jent_testing_init()` and forwarding raw high-resolution timestamp samples from `jent_get_nstime()` into the optional ring buffer.

## Risks
- Health-test handling is intentionally severe in FIPS mode: a permanent collector failure leads to `panic()`, so bugs or platform regressions here can become system-wide availability failures rather than recoverable RNG errors.
- The helper functions are part of the standalone engine's ABI within the subtree; changing their semantics without coordinating `jitterentropy.c` would break entropy collection in subtle ways.

## Test/Build Signals
- Successful module init and registration of `jitterentropy_rng` are the key build/runtime signals, with initialization failures explicitly logged when the host is non-compliant.
- The strongest runtime validation is that callers can read RNG bytes without intermittent `-EAGAIN` or permanent health failures, and that FIPS-mode systems either pass startup tests or halt immediately.
