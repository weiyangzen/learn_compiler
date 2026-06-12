# Research: sources/linux/crypto/asymmetric_keys/selftest_rsa.c

## Purpose
Provides embedded RSA X.509 certificate, detached payload, and PKCS#7 signature vectors for the FIPS signature selftest harness.

## Important APIs/data structures
- `certs_selftest_rsa_keys[]`: DER-encoded 4096-bit RSA certificate.
- `certs_selftest_rsa_data[]`: detached plaintext.
- `certs_selftest_rsa_sig[]`: PKCS#7 detached signature using PKCS#1 v1.5 with SHA-256.
- `fips_signature_selftest_rsa()`: forwards the buffers into the generic harness.

## Control flow
- Like the ECDSA file, this is mostly data definition.
- The only executable path is `fips_signature_selftest_rsa()`, which calls `fips_signature_selftest("RSA", ...)`.

## Dependencies
- Shared harness from `selftest.h`.
- Build-time `__initconst` handling for embedded blobs.

## Integration points
- Invoked by `selftest.c` when the RSA selftest option is enabled.
- Validates the RSA portion of the same end-to-end X.509 and PKCS#7 verification pipeline used in production.

## Risks
- Coverage is limited to a single RSA mode and fixed vectors.
- The file contributes to fatal boot-time failures when FIPS selftests are enabled and these vectors no longer verify.

## Test/build signals
- Test signal: pure RSA vector provider for the FIPS selftest path.
- Build signal: conditionally linked by `CONFIG_FIPS_SIGNATURE_SELFTEST_RSA`.
