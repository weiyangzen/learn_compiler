# Research: sources/linux/lib/crypto/tests/ghash_kunit.c

## Purpose

`ghash_kunit.c` adapts GHASH to the shared hash KUnit template, adds GHASH-specific key-preparation tests, and provides an optional benchmark. It validates normal hash behavior, carryless-multiplication edge cases, guarded key buffers, minimum key alignment, and preparation behavior in interrupt contexts.

## Important APIs/Data Structures

- `static struct ghash_key test_key` is the fixed prepared key used to treat GHASH as an unkeyed hash for the shared template.
- `ghash_init_withtestkey()` and `ghash_withtestkey()` wrap `ghash_init()` and `ghash()` with `test_key`.
- Template macros map `HASH`, `HASH_CTX`, `HASH_SIZE`, `HASH_INIT`, `HASH_UPDATE`, and `HASH_FINAL` onto the GHASH API.
- `check_key_consistency()` verifies two prepared keys are byte-identical and produce identical hashes.
- `struct ghash_irq_test_state` carries expected prepared-key output for IRQ-context testing.

## Control Flow

Suite initialization deterministically generates a raw 16-byte key, prepares it into `test_key`, then calls the shared hash suite initializer to allocate the guarded buffer. The included template expands into generic KUnit cases for vectors, all lengths to 4096, incremental updates, guarded buffers, overlap behavior, alignment consistency, context zeroization, interrupt-context hashing, and benchmarking. GHASH-specific tests prepare all-ones keys/messages, compare guarded and regular key preparation, test minimally aligned `struct ghash_key` placement, and run `ghash_preparekey()` through `kunit_run_irq_test()`.

## Dependencies

The file depends on `<crypto/gf128hash.h>`, `ghash-testvecs.h`, and `hash-test-template.h`. Through the template it also depends on KUnit, guarded `vmalloc()` buffers, deterministic random helpers, interrupt-context KUnit helpers, timekeeping, and `CONFIG_CRYPTO_LIB_BENCHMARK` for benchmarks.

## Integration Points

The suite registers as `ghash`. It integrates the GF(2^128) GHASH library APIs with the generic hash test template and consumes `ghash_allones_hashofhashes` from the vector header for implementation-specific overflow stress.

## Risks

GHASH implementations often have architecture-specific vectorized paths, so the alignment and IRQ-context tests guard against hidden FPU/vector assumptions. The all-ones test targets overflow bugs in implementations that emulate carryless multiplication with standard multiplication. The template treats GHASH as unkeyed by fixing `test_key`, so separate key-specific checks in this file are essential.

## Test/Build Signals

Build success requires GHASH symbols from `gf128hash.h` and the shared template macros to match the GHASH API. Runtime success means generic hash tests pass, guarded/minimally aligned keys produce identical prepared keys and hashes, IRQ preparation agrees with task-context preparation, and the benchmark case skips unless benchmarking is enabled.
