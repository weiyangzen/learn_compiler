# Research: sources/linux/lib/crypto/tests/sha1_kunit.c

## Purpose

`sha1_kunit.c` instantiates the shared hash KUnit template for SHA-1 and HMAC-SHA1. It supplies macro bindings, imports vectors, registers the suite, and includes the optional benchmark case.

## Important APIs/Data Structures

- Hash macros map to `sha1`, `struct sha1_ctx`, `SHA1_DIGEST_SIZE`, `sha1_init`, `sha1_update`, and `sha1_final`.
- HMAC macros map to `hmac_sha1_key`, `hmac_sha1_ctx`, `hmac_sha1_preparekey`, `hmac_sha1_init`, `hmac_sha1_update`, `hmac_sha1_final`, `hmac_sha1`, and `hmac_sha1_usingrawkey`.
- `hash_test_cases[]` contains `HASH_KUNIT_CASES`, `benchmark_hash`, and the terminator.
- `hash_test_suite` registers the KUnit suite name `sha1`.

## Control Flow

The file includes the SHA-1 vector header, defines the shared-template macros, then includes `hash-test-template.h`. KUnit invokes the generated suite initializer, runs generic SHA-1 and HMAC-SHA1 cases plus the benchmark case, and invokes the generated suite exit hook.

## Dependencies

The file depends on `<crypto/sha1.h>`, `sha1-testvecs.h`, and `hash-test-template.h`. Template expansion adds KUnit, vmalloc, interrupt-context helper, atomics, and timing dependencies.

## Integration Points

The suite registers as `sha1` and exercises the SHA-1/HMAC-SHA1 crypto library APIs through the common hash-test contract. It shares the same test surface as MD5 and SHA-224 wrappers, making failures comparable across digest implementations.

## Risks

Incorrect macro definitions are the primary local risk because the rest of the behavior is template-generated. SHA-1's security status is separate from implementation correctness; passing this suite does not make SHA-1 appropriate for collision-resistant uses.

## Test/Build Signals

Build success confirms the SHA-1 API names and context types match the template. Runtime success means generated SHA-1 and HMAC-SHA1 tests pass, context zeroization and interrupt-context checks succeed, and the benchmark skips unless `CONFIG_CRYPTO_LIB_BENCHMARK` is enabled.
