# Research: sources/linux/crypto/asymmetric_keys/selftest.h

## Purpose
Declares the shared selftest harness API and conditionally exposes RSA/ECDSA selftest entry points based on build configuration.

## Important APIs/data structures
- `fips_signature_selftest()`: common helper invoked by concrete test-vector files.
- `fips_signature_selftest_rsa()` and `fips_signature_selftest_ecdsa()` declarations or no-op inline fallbacks depending on `CONFIG_FIPS_SIGNATURE_SELFTEST_RSA` / `CONFIG_FIPS_SIGNATURE_SELFTEST_ECDSA`.

## Control flow
- No executable logic beyond the inline no-op fallbacks.
- `selftest.c` includes this header and can call both subtests unconditionally because disabled configurations compile to empty inline functions.

## Dependencies
- Depends on the FIPS selftest Kconfig symbols.
- Used only within the asymmetric-key selftest compilation unit set.

## Integration points
- Bridges the generic harness in `selftest.c` with the vector providers in `selftest_rsa.c` and `selftest_ecdsa.c`.

## Risks
- Very low; the main concern is keeping the declarations synchronized with the implementation files and Kconfig options.

## Test/build signals
- Build signal: header-only configuration shim for FIPS selftests.
- No runtime behavior by itself.
