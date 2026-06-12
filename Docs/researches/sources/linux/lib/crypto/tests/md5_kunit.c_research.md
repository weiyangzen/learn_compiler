# Research: sources/linux/lib/crypto/tests/md5_kunit.c

## Purpose

`md5_kunit.c` instantiates the shared hash KUnit template for MD5 and HMAC-MD5. It supplies the MD5 API bindings, imports generated vectors, registers the KUnit suite, and includes the optional benchmark.

## Important APIs/Data Structures

- `HASH`, `HASH_CTX`, `HASH_SIZE`, `HASH_INIT`, `HASH_UPDATE`, and `HASH_FINAL` map to `md5`, `struct md5_ctx`, `MD5_DIGEST_SIZE`, `md5_init`, `md5_update`, and `md5_final`.
- HMAC macros map to `hmac_md5_key`, `hmac_md5_ctx`, `hmac_md5_preparekey`, `hmac_md5_init`, `hmac_md5_update`, `hmac_md5_final`, `hmac_md5`, and `hmac_md5_usingrawkey`.
- `hash_test_cases[]` includes `HASH_KUNIT_CASES` and `benchmark_hash`.
- `hash_test_suite` registers the suite name `md5`.

## Control Flow

Compilation includes `md5-testvecs.h`, defines the template macros, then includes `hash-test-template.h`, which emits all test functions. At runtime KUnit calls `hash_suite_init()` to allocate the guarded buffer, runs the generated MD5 and HMAC-MD5 cases, optionally runs the benchmark, and calls `hash_suite_exit()` for cleanup.

## Dependencies

The file depends on `<crypto/md5.h>`, `md5-testvecs.h`, and `hash-test-template.h`. Through the template it also uses KUnit, vmalloc, interrupt-context test helpers, atomics, timekeeping, and `CONFIG_CRYPTO_LIB_BENCHMARK`.

## Integration Points

The suite integrates MD5 and HMAC-MD5 library APIs with the generic hash test contract. It is a thin per-algorithm wrapper whose main responsibility is keeping macro bindings consistent with the crypto header.

## Risks

Most behavioral risk lives in the shared template and MD5 implementation. In this file, incorrect macro binding could silently test the wrong entry point or omit HMAC coverage. Because MD5 is security-legacy, passing tests should not be interpreted as an endorsement for new security uses.

## Test/Build Signals

Build success confirms the MD5 and HMAC-MD5 API names and context types match the template. Runtime success means the `md5` KUnit suite passes all generated hash and HMAC cases, and the benchmark case skips unless benchmarking is enabled.
