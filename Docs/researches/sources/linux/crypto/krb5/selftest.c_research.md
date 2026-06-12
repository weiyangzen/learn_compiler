# Research: sources/linux/crypto/krb5/selftest.c

## Purpose
Implements the in-kernel Kerberos 5 crypto selftest driver. It decodes static vector strings into `krb5_buffer` objects, runs pseudo-random function, key-derivation, encryption, decryption, and MIC checks against the Kerberos profile hooks, and returns the first failure as a hard error so algorithm registration can treat the profile as unhealthy.

## Important APIs/data structures
`struct krb5_buffer` is the working binary container for decoded vectors and transient outputs. `enum which_key` selects `Kc`, `Ke`, or `Ki` derivation paths. The `VALID()` and `CHECK()` macros convert malformed vectors or mismatches into `-EBADMSG` while logging the failing file and line. Main entry points are `krb5_test_one_prf()`, `krb5_test_key()`, `krb5_test_one_enc()`, `krb5_test_one_mic()`, and `krb5_selftest()`.

## Control flow
`krb5_selftest()` iterates the static vector tables exported by the companion data file. Each test case resolves an enctype through `crypto_krb5_find_enctype()`, allocates buffers with `prep_buf()`, decodes hex or quoted literals with `load_buf()`, invokes the relevant Kerberos profile callbacks or helper derivation routines, compares the result with the expected bytes, and tears all temporary buffers down through `clear_buf()`. Encryption and MIC cases additionally allocate request state, build scatterlists, and exercise the AEAD/hash plumbing used by the live implementation.

## Dependencies
Depends on the local Kerberos internal header for enctype descriptors, test-vector structure definitions, and helpers such as `krb5_derive_Kc()` and `crypto_krb5_find_enctype()`. It also uses generic Linux helpers from `<linux/hex.h>` and `<linux/slab.h>`, plus Crypto API hash, skcipher, and AEAD request machinery via `<crypto/hash.h>` and `<crypto/skcipher.h>`.

## Integration points
This file is the verification surface for the new Kerberos crypto code: it consumes vector arrays from `selftest_data.c`, resolves real enctypes and profile callbacks supplied elsewhere in the Kerberos subsystem, and validates that the `krb5enc` wrapper and MIC generation logic produce RFC-shaped outputs. Its return value is suited for use during module or algorithm initialization as a gate before exposing Kerberos algorithms to consumers.

## Risks
The code is only as broad as the embedded vector set, so unsupported enctypes or untested edge cases will be skipped or missed rather than proved correct. Because the tests are synchronous and allocation-heavy, failures can be caused by infrastructure issues such as memory pressure as well as crypto mismatches. String-driven test data decoding also means malformed vector literals can surface as validation failures before any algorithm logic runs.

## Test/build signals
Strong runtime signal comes from `krb5_selftest()` completing without logging `TESTINVAL` or `TESTFAIL`. Build signals are straightforward: the file must compile with Kerberos internal declarations, hash/skcipher request APIs, and the vector structure types all in agreement. At runtime, successful PRF, key, encryption, and MIC comparisons indicate the Kerberos profiles and wrappers are wired correctly.
