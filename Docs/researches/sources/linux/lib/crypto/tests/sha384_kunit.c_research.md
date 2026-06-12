# Research: sources/linux/lib/crypto/tests/sha384_kunit.c

## Purpose
This file instantiates KUnit tests and an optional benchmark for SHA-384 and HMAC-SHA384 through the shared hash-test template. It is intentionally thin and delegates most behavior to the template and generated vectors.

## Important APIs/Data Structures
Macro definitions bind the template to `sha384`, `sha384_ctx`, `SHA384_DIGEST_SIZE`, `sha384_init()`, `sha384_update()`, and `sha384_final()`. HMAC macros bind `hmac_sha384_key`, `hmac_sha384_ctx`, prepare/init/update/final helpers, one-shot `hmac_sha384()`, and raw-key `hmac_sha384_usingrawkey()`.

## Control Flow
At compile time, the template expands `HASH_KUNIT_CASES` and support functions. Runtime control is the KUnit suite calling the generated hash/HMAC tests followed by `benchmark_hash`. The suite uses `hash_suite_init` and `hash_suite_exit` supplied by the template.

## Dependencies
The file depends on `<crypto/sha2.h>`, `sha384-testvecs.h`, `hash-test-template.h`, KUnit declarations from the included template context, and module metadata macros.

## Integration Points
The registered suite name is `sha384`. It exercises the SHA-2 library's SHA-384 and HMAC-SHA384 APIs and integrates with KUnit through `kunit_test_suite(hash_test_suite)`.

## Risks
Because this wrapper is macro-driven, a typo in any macro silently redirects the whole generated test body to the wrong function or type. There are no SHA-384-specific edge-case tests beyond the generic template and benchmark.

## Test/Build Signals
Build failures expose mismatched SHA-384/HMAC API names or missing template expectations. KUnit runtime failures indicate vector mismatch, HMAC mismatch, template harness problems, or benchmark skip/info behavior depending on build configuration.
