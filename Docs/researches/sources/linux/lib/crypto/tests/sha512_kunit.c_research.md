# Research: sources/linux/lib/crypto/tests/sha512_kunit.c

## Purpose
This file instantiates the shared hash KUnit template for SHA-512 and HMAC-SHA512. It registers a compact suite made from generated correctness cases plus the generic hash benchmark.

## Important APIs/Data Structures
Macros map the template to `sha512`, `sha512_ctx`, `SHA512_DIGEST_SIZE`, `sha512_init()`, `sha512_update()`, and `sha512_final()`. HMAC macros map to `hmac_sha512_key`, `hmac_sha512_ctx`, `hmac_sha512_preparekey()`, `hmac_sha512_init()`, `hmac_sha512_update()`, `hmac_sha512_final()`, `hmac_sha512()`, and `hmac_sha512_usingrawkey()`.

## Control Flow
The template expands into the actual test cases and setup/teardown helpers. The local `hash_test_cases[]` appends `HASH_KUNIT_CASES` and `benchmark_hash`, then the `hash_test_suite` registers them under the name `sha512`.

## Dependencies
The source depends on `<crypto/sha2.h>`, `sha512-testvecs.h`, `hash-test-template.h`, KUnit suite infrastructure, and module metadata macros.

## Integration Points
The suite integrates with the SHA-2 library implementation and KUnit. Its only local integration behavior is selecting the SHA-512/HMAC-SHA512 function names and vector header.

## Risks
The wrapper has little local logic, so risk is concentrated in macro accuracy and template compatibility. It does not add SHA-512-specific edge cases beyond generated vector coverage.

## Test/Build Signals
Build success indicates the SHA-512 and HMAC-SHA512 APIs match the template's expected signatures. Runtime KUnit output reports vector correctness and optional benchmark behavior through the `sha512` suite.
