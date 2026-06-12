# Research: sources/linux/net/sunrpc/auth_gss/gss_krb5_keys.c

## Purpose
`gss_krb5_keys.c` implements Kerberos 5 key derivation algorithms used by supported RPCSEC_GSS Kerberos enctypes: RFC 3961/3962 n-fold and DK, RFC 6803 CMAC feedback KDF, and RFC 8009 HMAC-SHA2 KDF.

## Important APIs and Data Structures
- `krb5_nfold()` implements the RFC 3961 n-fold operation and is exported for KUnit.
- `krb5_DK()` derives raw key bytes by repeatedly encrypting folded constants.
- `krb5_random_to_key_v2()` validates and copies random bits to protocol keys for supported AES/Camellia-style key sizes.
- `krb5_derive_key_v2()` implements the RFC 3962 derivation path.
- `krb5_kdf_feedback_cmac()` implements the RFC 6803 SP800-108 feedback CMAC derivation.
- `krb5_kdf_hmac_sha2()` implements the RFC 8009 HMAC-SHA2 derivation path.

## Control Flow
For older AES-SHA1 enctypes, the caller supplies a usage label, `krb5_DK()` folds it to cipher block size if needed, encrypts blocks until enough random bits exist, and `krb5_random_to_key_v2()` copies the result into the output key. For Camellia, feedback CMAC starts with a zero step, repeatedly computes `K(i)` over the previous step, counter, constant, separator, and output bit length, then truncates to requested output length. For AES-SHA2, a single HMAC output over counter, label, separator, and bit length is truncated.

## Dependencies
This file depends on Linux crypto shash/skcipher APIs, `lcm()`, XDR netobj types, Kerberos enctype metadata from `gss_krb5_internal.h`, and KUnit visibility.

## Integration Points
`gss_krb5_mech.c` assigns these functions to `gss_krb5_enctype.derive_key`. The context import path derives initiator and acceptor encryption, signing, and integrity subkeys via the inline `krb5_derive_key()` wrapper. `gss_krb5_test.c` validates all derivation paths with RFC vectors.

## Risks
Key derivation is protocol-critical and sensitive to byte order, usage labels, output bit lengths, and truncation lengths. `krb5_kdf_feedback_cmac()` notes it does not handle partial-block key sizes; current enctypes fit that assumption. Sensitive intermediate buffers must be freed with `kfree_sensitive()` and stack hash descriptors zeroed. Incorrect crypto algorithm names in enctype profiles would cause allocation failures here.

## Test and Build Signals
KUnit suites cover RFC 3961 n-fold, RFC 6803 KDF, and RFC 8009 KDF vectors, skipping enctypes not compiled in. Build coverage depends on selected `CONFIG_RPCSEC_GSS_KRB5_ENCTYPES_*` and availability of corresponding crypto algorithms.
