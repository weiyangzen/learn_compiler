# Research: sources/linux/crypto/asymmetric_keys/selftest_ecdsa.c

## Purpose
Provides embedded ECDSA X.509 certificate, detached data, and PKCS#7 signature test vectors for the FIPS signature selftest harness.

## Important APIs/data structures
- `certs_selftest_ecdsa_keys[]`: DER-encoded P-256 certificate.
- `certs_selftest_ecdsa_data[]`: detached plaintext payload.
- `certs_selftest_ecdsa_sig[]`: PKCS#7 detached signature using ECDSA with SHA-256.
- `fips_signature_selftest_ecdsa()`: invokes the shared harness with those buffers.

## Control flow
- There is no complex logic: the file packages static byte arrays and forwards them to `fips_signature_selftest("ECDSA", ...)`.
- Execution happens only if the generic selftest harness is built and calls this function.

## Dependencies
- Shared harness declaration from `selftest.h`.
- `__initconst` and module infrastructure.

## Integration points
- Used exclusively by `selftest.c` through the conditional declaration in `selftest.h`.
- Exercises the same PKCS#7/X.509 verification path used for real detached signatures.

## Risks
- Coverage is limited to one ECDSA curve and one hash/signature style.
- Any change to the parser or verifier stack that invalidates these vectors will cause the boot-time selftest to fail.

## Test/build signals
- Test signal: this file is pure selftest vector content for `CONFIG_FIPS_SIGNATURE_SELFTEST_ECDSA`.
- Build signal: linked into `x509_selftest.o` only when the ECDSA sub-option is enabled.
