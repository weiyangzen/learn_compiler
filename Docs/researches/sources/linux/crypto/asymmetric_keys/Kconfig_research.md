# Research: sources/linux/crypto/asymmetric_keys/Kconfig

## Purpose
Declares the configuration surface for the asymmetric key subsystem, including the base key type, public-key subtype, X.509 and PKCS parsers, PE verification, and FIPS signature selftests.

## Important APIs/data structures
- `ASYMMETRIC_KEY_TYPE`: enables the base asymmetric key type on top of the kernel keyring subsystem.
- `ASYMMETRIC_PUBLIC_KEY_SUBTYPE`: enables software-backed public-key operations and selects crypto dependencies.
- `X509_CERTIFICATE_PARSER`, `PKCS8_PRIVATE_KEY_PARSER`, `PKCS7_MESSAGE_PARSER`: gate the parser modules in this directory.
- `PKCS7_TEST_KEY`: enables the PKCS#7 test key type.
- `SIGNED_PE_FILE_VERIFICATION`: enables Authenticode-style PE verification.
- `FIPS_SIGNATURE_SELFTEST` with RSA/ECDSA sub-options: controls built-in verification selftests.

## Control flow
- This file does not execute runtime logic; it controls which source files compile and which dependencies are selected.
- Parser and verification options layer on top of one another: PKCS#7 depends on X.509, PE verification depends on built-in PKCS#7 support, and FIPS selftest depends on parser availability plus required algorithms.
- The ML-DSA authattrs waiver option conditionally loosens PKCS#7 rejection rules when that algorithm family is enabled.

## Dependencies
- Depends heavily on `KEYS`, `ASN1`, `OID_REGISTRY`, and specific crypto algorithm selections such as `CRYPTO_SIG`, `CRYPTO_HASH`, `CRYPTO_RSA`, and `CRYPTO_ECDSA`.
- Ties into system verification and trusted keyring features for test-key and PE-verification options.

## Integration points
- Drives which modules in `asymmetric_keys/Makefile` are built.
- Encodes policy decisions that affect parser behavior, especially PKCS#7 handling and FIPS selftests.

## Risks
- Misconfigured dependencies can build an incomplete verification stack that returns `-ENOPKG` at runtime.
- The ML-DSA waiver option explicitly trades stricter attribute validation for compatibility.
- Some features require built-in rather than modular composition, notably PE verification depending on `PKCS7_MESSAGE_PARSER=y`.

## Test/build signals
- Build signal: direct source of all `CONFIG_*` feature gates for the listed asymmetric key files.
- Test signal: `FIPS_SIGNATURE_SELFTEST` and its RSA/ECDSA sub-options explicitly wire in verification selftests.
