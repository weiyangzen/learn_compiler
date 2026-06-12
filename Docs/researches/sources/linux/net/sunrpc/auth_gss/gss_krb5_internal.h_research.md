# Research: sources/linux/net/sunrpc/auth_gss/gss_krb5_internal.h

## Purpose
`gss_krb5_internal.h` defines the private Kerberos 5 RPCSEC_GSS mechanism contract shared by mechanism registration, key derivation, MIC handling, wrapping, encryption, and KUnit tests.

## Important APIs and Data Structures
- `struct gss_krb5_enctype` describes one Kerberos enctype: numeric IDs, crypto algorithm names, checksum/key lengths, key derivation callback, encrypt/decrypt callbacks, MIC callbacks, and wrap/unwrap callbacks.
- `struct krb5_ctx` stores imported context state, selected enctype, crypto transforms, derived keys/checksum buffers, sequence counters, end time, and mechanism OID.
- `krb5_derive_key()` builds the standard five-octet usage label and dispatches to the enctype's derive function.
- Function prototypes cover RFC 4121 MIC/wrap v2, RFC 3962/6803/8009 key derivation, confounder generation, checksumming, XDR buffer head extension, AES and encrypt-then-MAC crypto paths.
- `EXPORT_SYMBOL_IF_KUNIT` prototypes expose internals only for KUnit when enabled.

## Control Flow
The header does not execute logic except the inline key derivation helper. Runtime flow starts with a `krb5_ctx` imported by `gss_krb5_mech.c`, which selects a `gss_krb5_enctype`. Later MIC, wrap, and crypto paths call through that profile's function pointers, allowing AES-SHA1, Camellia-CMAC, and AES-SHA2 variants to share high-level token logic but use different KDF and encryption/checksum semantics.

## Dependencies
It depends on SunRPC Kerberos constants from public headers, XDR buffer/netobj types, Linux atomics/time types, and the kernel crypto API transform types.

## Integration Points
All Kerberos implementation files in this work item include this header. `gss_krb5_mech.c` fills enctype profiles and `krb5_ctx`; `gss_krb5_keys.c` implements derivation callbacks; `gss_krb5_crypto.c` implements encryption/decryption helpers; `gss_krb5_seal.c`, `gss_krb5_unseal.c`, and `gss_krb5_wrap.c` implement per-message operations; `gss_krb5_test.c` uses the KUnit-visible functions.

## Risks
The structure fields encode cryptographic protocol invariants. Incorrect key lengths, usage constants, or callback assignment would silently break interoperability or security. `krb5_ctx` contains sensitive material, so allocation/free paths must clear session keys and free crypto transforms. The inline `krb5_derive_key()` assumes `GSS_KRB5_K5CLENGTH` matches the five-byte usage label layout.

## Test and Build Signals
KUnit coverage in `gss_krb5_test.c` validates exported lookup, n-fold, CBC-CTS, checksums, KDFs, and encrypt-then-MAC helpers for available enctypes. Build signals include successful compilation across different `CONFIG_RPCSEC_GSS_KRB5_ENCTYPES_*` combinations.
