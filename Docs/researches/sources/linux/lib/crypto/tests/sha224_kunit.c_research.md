# Research: sources/linux/lib/crypto/tests/sha224_kunit.c

## Purpose

`sha224_kunit.c` instantiates the shared hash KUnit template for SHA-224 and HMAC-SHA224. It maps the SHA-224 crypto API into the template, imports generated vectors, registers the suite, and includes optional benchmarking.

## Important APIs/Data Structures

- Hash macros map to `sha224`, `struct sha224_ctx`, `SHA224_DIGEST_SIZE`, `sha224_init`, `sha224_update`, and `sha224_final`.
- HMAC macros map to `hmac_sha224_key`, `hmac_sha224_ctx`, `hmac_sha224_preparekey`, `hmac_sha224_init`, `hmac_sha224_update`, `hmac_sha224_final`, `hmac_sha224`, and `hmac_sha224_usingrawkey`.
- `hash_test_cases[]` includes generated `HASH_KUNIT_CASES`, `benchmark_hash`, and the terminator.
- `hash_test_suite` registers the suite name `sha224`.

## Control Flow

The file includes SHA-224 vectors, defines template macros, and includes `hash-test-template.h`, which emits all test logic. At runtime KUnit uses the generated suite init/exit hooks for guarded-buffer allocation and cleanup, runs the shared SHA-224/HMAC-SHA224 cases, and runs or skips the benchmark depending on configuration.

## Dependencies

The file depends on `<crypto/sha2.h>`, `sha224-testvecs.h`, and `hash-test-template.h`. Template expansion also depends on KUnit, vmalloc, IRQ-context test helpers, atomics, memory helpers, and timekeeping.

## Integration Points

The suite registers as `sha224` and exercises SHA-224 and HMAC-SHA224 library entry points through the same generic test contract used by other digest wrappers.

## Risks

Local risk is mostly macro-binding drift if crypto API names or context types change. The template expects finalization to zeroize contexts and supports interrupt-context usage; SHA-224 implementation changes must preserve those tested behaviors or intentionally adjust the contract.

## Test/Build Signals

Build success confirms SHA-224 and HMAC-SHA224 symbols match the template. Runtime success means all generated vector, length, incremental, safety, zeroization, IRQ, HMAC, and optional benchmark checks behave as expected.
