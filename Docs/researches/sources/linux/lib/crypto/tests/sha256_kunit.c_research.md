# Research: sources/linux/lib/crypto/tests/sha256_kunit.c

## Purpose
This file instantiates KUnit tests and benchmarks for SHA-256 and HMAC-SHA256, then adds targeted tests for the optimized two-message finalization helper `sha256_finup_2x()`. It validates correctness, context immutability, guarded-buffer behavior, huge byte counters, and optional benchmark throughput.

## Important APIs/Data Structures
The file maps the shared hash-test template onto SHA-256 with macros including `HASH sha256`, `HASH_CTX sha256_ctx`, `HASH_INIT sha256_init`, `HASH_UPDATE sha256_update`, and HMAC equivalents such as `HMAC hmac_sha256`. Local helpers include `alloc_guarded_buf()`, which returns a pointer ending exactly at a page boundary after a `vmalloc()` allocation, and `free_guarded_buf()`, registered as a KUnit cleanup action.

## Control Flow
Template-generated cases come from `HASH_KUNIT_CASES`. `test_sha256_finup_2x()` allocates guarded inputs, outputs, and a context, randomizes data and salt, then repeatedly compares `sha256_finup_2x()` against independent `sha256_update()`/`sha256_final()` computations. `test_sha256_finup_2x_defaultctx()` compares explicit initialized context behavior with `ctx == NULL`. `test_sha256_finup_2x_hugelen()` seeds the bytecount above 32 bits and checks consistency across alignments. `benchmark_sha256_finup_2x()` skips unless benchmarking is enabled and the architecture path is optimized, then measures repeated 4 KiB paired hashing.

## Dependencies
The file depends on `<crypto/sha2.h>`, `sha256-testvecs.h`, and `hash-test-template.h`. It also uses KUnit assertions/actions, `vmalloc()`/`vfree()`, page-size rounding, random test helpers from the template context, `ktime_get_ns()`, preemption controls, and `CONFIG_CRYPTO_LIB_BENCHMARK`.

## Integration Points
It registers a suite named `sha256` through `kunit_test_suite(hash_test_suite)`. The test file directly exercises exported library APIs from the SHA-2 implementation, especially `sha256_finup_2x()` and `sha256_finup_2x_is_optimized()`, and uses the generated test vectors as the baseline for the generic template.

## Risks
Guarded-buffer allocation assumes the end-of-allocation pointer plus an unmapped following page reliably catches overreads and overwrites. The two-message helper is sensitive to context aliasing and must not modify the input context; this file explicitly asserts that contract. Benchmark results are configuration- and CPU-dependent and are not correctness gates.

## Test/Build Signals
Build success confirms the SHA-256 and HMAC macro interface matches `hash-test-template.h`. Runtime KUnit signals include vector mismatches, guarded-buffer faults, context mutation failures, huge-length mismatches, and benchmark skip/info output depending on configuration and architecture support.
