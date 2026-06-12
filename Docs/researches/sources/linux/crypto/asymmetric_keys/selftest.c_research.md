# Research: sources/linux/crypto/asymmetric_keys/selftest.c

## Purpose
Runs built-in FIPS-oriented signature verification selftests for the X.509 plus PKCS#7 verification stack during late init.

## Important APIs/data structures
- `fips_signature_selftest()`: common driver that sets up a temporary keyring, loads X.509 certs, parses a PKCS#7 signature, supplies detached data, verifies the message, validates trust, and panics on failure.
- `fips_signature_selftest_rsa()` / `fips_signature_selftest_ecdsa()`: architecture-specific test data drivers declared in `selftest.h`.

## Control flow
- `late_initcall(fips_signature_selftest_init)` runs after most initialization.
- The init function invokes RSA and ECDSA selftest entry points.
- `fips_signature_selftest()` allocates a temporary `.certs_selftest` keyring, loads the built-in cert list with `x509_load_certificate_list()`, parses the detached PKCS#7 message, supplies the data bytes, runs `pkcs7_verify()`, and then `pkcs7_validate_trust()`.
- Any failure calls `panic()`, making the selftest gating behavior explicit.

## Dependencies
- PKCS#7 parsing and verification stack.
- X.509 loader and parser.
- Kernel keyring allocation and credential infrastructure.

## Integration points
- Consumes the concrete test vectors defined in `selftest_rsa.c` and `selftest_ecdsa.c`.
- Validates interaction among X.509 loading, PKCS#7 parsing, message verification, and trust chaining.

## Risks
- Failures are fatal by design because this is part of a FIPS selftest path.
- The selftest only covers the included test vectors; it is not exhaustive across all supported algorithms or policy modes.

## Test/build signals
- Test signal: this file is itself the test harness for `CONFIG_FIPS_SIGNATURE_SELFTEST`.
- Build signal: linked into `x509_selftest.o` only when the FIPS selftest option is enabled.
- Runtime signal: uses `late_initcall`, so it runs automatically during boot/init.
