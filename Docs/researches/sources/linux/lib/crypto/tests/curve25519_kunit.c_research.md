# Research: sources/linux/lib/crypto/tests/curve25519_kunit.c

## Purpose

`curve25519_kunit.c` provides KUnit known-answer tests and an optional benchmark for the kernel's Curve25519 library implementation. It validates scalar multiplication against embedded vectors, checks the basepoint helper against direct multiplication by the RFC 7748 basepoint, and reports throughput when crypto library benchmarking is enabled.

## Important APIs/Data Structures

- `struct curve25519_test_vector` stores a 32-byte private scalar, 32-byte public input, expected 32-byte result, and a `valid` return expectation.
- `curve25519_test_vectors[]` is the embedded vector corpus, including normal RFC-style examples, Wycheproof edge cases, twist inputs, low-order public keys, public keys at or above the field modulus, overflow checks, and scalar edge cases.
- `test_curve25519()` exercises `curve25519()`.
- `test_curve25519_basepoint()` compares `curve25519_generate_public()` with `curve25519(..., { 9 })`.
- `benchmark_curve25519()` times repeated `curve25519()` calls under `CONFIG_CRYPTO_LIB_BENCHMARK`.

## Control Flow

The main test iterates over `curve25519_test_vectors`, computes `curve25519(out, private, public)`, then checks both the boolean return value and the output buffer. Invalid low-order cases are expected to return false and produce all-zero results. The basepoint test generates five random private inputs and confirms that the public-key generation helper is equivalent to explicit scalar multiplication against the basepoint byte string. The benchmark warms up with a fixed vector, disables preemption around the measured loop, and prints operations per second.

## Dependencies

The file depends on `<crypto/curve25519.h>` for key sizes and crypto APIs, `<kunit/test.h>` for the KUnit suite, and `<linux/timekeeping.h>` for benchmark timing. It also uses `get_random_bytes()`, `IS_ENABLED(CONFIG_CRYPTO_LIB_BENCHMARK)`, `ktime_get_ns()`, `preempt_disable()`, `preempt_enable()`, `div64_u64()`, and `NSEC_PER_SEC`.

## Integration Points

The suite registers as `curve25519` through `kunit_test_suite(curve25519_test_suite)`. It is intended to be built with the Linux crypto library tests and exercises public APIs exported by the Curve25519 library implementation rather than private internals.

## Risks

The vector table encodes subtle acceptance semantics: some non-canonical or twist public inputs are valid, while low-order inputs must be rejected. A change that only checks output bytes but not the return value could miss security-relevant rejection behavior. The basepoint randomized test is small and probabilistic, so it complements but does not replace deterministic vectors. Benchmark timing disables preemption and should remain gated by the benchmark config option.

## Test/Build Signals

Build success requires the Curve25519 library and KUnit infrastructure. Runtime success means all vectors match expected return values and results, the generated-public helper agrees with direct basepoint multiplication, and the optional benchmark prints an ops/s rate only when `CONFIG_CRYPTO_LIB_BENCHMARK` is enabled.
