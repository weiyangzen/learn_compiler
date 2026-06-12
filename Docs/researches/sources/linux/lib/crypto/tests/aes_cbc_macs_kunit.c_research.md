# Research: sources/linux/lib/crypto/tests/aes_cbc_macs_kunit.c

## Purpose
This file defines KUnit tests and an optional benchmark for AES-CMAC, AES-XCBC-MAC, and AES-CBC-MAC library functions.

## Important APIs/Data Structures
It uses a suite-global `struct aes_cmac_key test_key`, wrapper functions `aes_cmac_init_withtestkey()` and `aes_cmac_withtestkey()`, and `hash-test-template.h` macros to reuse generic hash tests.  Explicit test functions cover RFC 4493 CMAC, RFC 3566 XCBC-MAC, and RFC 3610 CBC-MAC-derived input.

## Control Flow
Suite init deterministically generates a 256-bit raw key, prepares `test_key`, and initializes the shared hash test template state.  Template-generated tests exercise one-shot and incremental AES-CMAC.  Dedicated tests prepare known keys, compute MACs, and compare against standard vectors.  The CBC-MAC test iterates over zero-padded lengths and all two-part split positions to verify incremental equivalence.

## Dependencies
It depends on `<crypto/aes-cbc-macs.h>`, local `aes-cmac-testvecs.h`, `hash-test-template.h`, KUnit, deterministic random helpers from the template, and the internal crypto namespace.

## Integration Points
The suite is registered with `kunit_test_suite(aes_cbc_macs_test_suite)` and built by `CRYPTO_LIB_AES_CBC_MACS_KUNIT_TEST`.  It validates the AES CBC-MAC library and indirectly the AES block backend selected for the platform.

## Risks
The template treats AES-CMAC as an unkeyed hash by relying on suite-global fixed key setup, so init ordering is important.  CBC-MAC behavior with trailing zeroes is intentionally checked up to the next AES block boundary and should not be generalized beyond this test's constructed CCM input.

## Test/Build Signals
Passing KUnit cases are the primary signal.  Enabling `CRYPTO_LIB_BENCHMARK` adds `benchmark_hash` runtime output for AES-CMAC performance.
