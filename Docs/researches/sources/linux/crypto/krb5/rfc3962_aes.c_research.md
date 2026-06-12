# Research: sources/linux/crypto/krb5/rfc3962_aes.c

## Purpose
- Declares the RFC3962 AES-based Kerberos enctypes and binds them to the shared RFC3961 simplified profile.
- The file is purely descriptive: it supplies the enctype metadata needed for the generic API and profile logic to instantiate AES128 and AES256 Kerberos crypto.

## Important APIs/Data Structures
- Exports two `const struct krb5_enctype` descriptors: `krb5_aes128_cts_hmac_sha1_96` and `krb5_aes256_cts_hmac_sha1_96`.
- Each descriptor specifies enctype/checksum numbers, user-facing names, AEAD/hash algorithm names, key and checksum lengths, block/confounder sizes, PRF/hash lengths, and `.profile = &rfc3961_simplified_profile`.

## Control Flow
- There is no runtime control flow beyond static descriptor lookup through `crypto_krb5_find_enctype()` in `krb5_api.c`.
- Once selected, the descriptor drives all later operations by telling shared code which lower-level algorithms to allocate and how large each key/checksum/confounder component should be.

## Dependencies
- Depends on `internal.h` for the `krb5_enctype` type and the `rfc3961_simplified_profile` extern.
- Runtime operation depends on the named lower-level algorithms `krb5enc(hmac(sha1),cts(cbc(aes)))`, `hmac(sha1)`, and `cts(cbc(aes))` being available under the selected kernel configuration.

## Integration Points
- Integrates into the public KRB5 API solely by being listed in `krb5_supported_enctypes[]` within `krb5_api.c`.
- The file is the metadata glue between protocol enctype numbers and the shared RFC3961 implementation machinery.

## Risks
- Any mistake in the descriptor constants would propagate into wrong buffer sizing, wrong key lengths, or failed runtime transform allocation while leaving the shared code untouched.
- Because the file contains no executable validation, name drift against the actual crypto algorithm registry would only surface at runtime as `-ENOPKG` or setkey failures.

## Test/Build Signals
- Build signals are trivial because the file is only static data, so the real signal is successful use of these descriptors by the Kerberos selftests and consumers.
- Correct interoperability depends on the descriptor fields matching RFC3962 and the lower-level crypto provider names available in the configured kernel.
