# Research: sources/linux/net/sunrpc/auth_gss/gss_krb5_test.c

## Purpose
`gss_krb5_test.c` is a KUnit module that validates SunRPC's Kerberos 5 RPCSEC_GSS cryptographic primitives against RFC test vectors and round-trip self-tests.

## Important APIs and Data Structures
- `struct gss_krb5_test_param` describes parameterized vector inputs: enctype, base keys, derived keys, usage labels, plaintexts, confounders, expected ciphertext/checksum/HMAC, and next IV.
- `DEFINE_HEX_XDR_NETOBJ()` and `DEFINE_STR_XDR_NETOBJ()` define static vector buffers as `struct xdr_netobj`.
- Common cases `kdf_case()` and `checksum_case()` exercise enctype-derived key callbacks and `gss_krb5_checksum()`.
- Specific cases cover `krb5_nfold()`, `krb5_cbc_cts_encrypt()`, RFC 6803 encryption/checksum, RFC 8009 encrypt-then-MAC, and encrypt/decrypt self-tests.
- `kunit_test_suites()` registers RFC 3961, RFC 3962, RFC 6803, RFC 8009, and encryption suites.

## Control Flow
Each parameterized KUnit case looks up the requested enctype and skips when that enctype is not compiled in. KDF tests derive subkeys and compare with expected vectors. Checksum tests derive signing keys, allocate crypto ahash transforms, compute checksums over XDR buffers, and compare. Encryption tests derive or install encryption/integrity keys, construct XDR buffers, call CBC-CTS and checksum helpers in the same order used by mechanism code, and compare ciphertext/HMAC. The final self-test encrypts and decrypts a plaintext for every available enctype profile and verifies round-trip identity.

## Dependencies
The test depends on KUnit, KUnit visibility exports from Kerberos internals, kernel crypto algorithms for configured enctypes, XDR buffer helpers, and Kerberos constants from public/internal headers.

## Integration Points
The Makefile builds this module under `CONFIG_RPCSEC_GSS_KRB5_KUNIT_TEST`. It imports the `EXPORTED_FOR_KUNIT_TESTING` namespace and calls functions exported conditionally from `gss_krb5_mech.c`, `gss_krb5_keys.c`, and `gss_krb5_crypto.c`.

## Risks
Tests skip unavailable enctypes, so a reduced config can pass while leaving some algorithms untested. The tests focus on crypto primitives and not the full RPCSEC_GSS upcall, credential, MIC token, or WRAP token state machines. Vector material assumes byte-oriented ASCII strings in some cases, as noted for RFC 6803 checksum tests. Crypto allocation failures in the test environment appear as KUnit assertion failures.

## Test and Build Signals
Passing KUnit suites are the key signal. Useful configurations enable `CONFIG_RPCSEC_GSS_KRB5_KUNIT_TEST` plus the desired enctype symbols so RFC 3961/3962/6803/8009 cases run rather than skip. Failures identify mismatched key derivation, checksum, ciphertext, HMAC, IV, or decrypt round-trip behavior.
