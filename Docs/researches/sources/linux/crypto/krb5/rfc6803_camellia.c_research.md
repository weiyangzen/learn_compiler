# Research: sources/linux/crypto/krb5/rfc6803_camellia.c

## Purpose
- Implements the RFC6803 Camellia-based Kerberos profile pieces, notably the KDF-FEEDBACK-CMAC derivation and PRF, and declares the Camellia enctype descriptors.
- It reuses the shared RFC3961 AEAD/MIC helpers but swaps in Camellia-CMAC-specific derivation behavior.

## Important APIs/Data Structures
- Key functions are `rfc6803_calc_KDF_FEEDBACK_CMAC()` and `rfc6803_calc_PRF()`, plus the private profile object `rfc6803_crypto_profile` and the descriptors `krb5_camellia128_cts_cmac` and `krb5_camellia256_cts_cmac`.
- The derivation logic uses transient `struct krb5_buffer` values `K` and `data` together with a keyed CMAC shash transform allocated from `krb5->cksum_name`.

## Control Flow
- The KDF routine repeatedly computes `CMAC(key, K(i-1) | i | constant | 0x00 | k)` and concatenates/truncates the resulting blocks until the requested key length is satisfied.
- The PRF first derives `Kp` from the protocol key and literal `"prf"`, then rekeys the CMAC shash with `Kp` and hashes the caller's octet string into the result buffer; encryption/decryption/MIC operations then dispatch through the reused shared helpers in the profile table.

## Dependencies
- Depends on the common Kerberos helpers from `internal.h`, the shash API, and availability of `cmac(camellia)` plus `cts(cbc(camellia))` under the configured crypto subsystem.
- Its profile deliberately reuses `authenc_derive_encrypt_keys()`, `rfc3961_derive_checksum_key()`, and `krb5_aead_encrypt()/decrypt()` from the shared RFC3961 implementation rather than reimplementing those data paths.

## Integration Points
- The file integrates Camellia support into the common KRB5 API by providing descriptors and a profile object compatible with the rest of the subtree's dispatch model.
- It also demonstrates the intended split between per-RFC derivation logic and shared AEAD/MIC framing logic in the Kerberos implementation.

## Risks
- The custom KDF manually assembles variable-length CMAC input records and copies truncated blocks into the caller buffer, so mistakes in length encoding or concatenation would break all derived keys for Camellia enctypes.
- Because the code reuses shared AEAD/MIC helpers, any mismatch between descriptor lengths here and those helpers' expectations would manifest as runtime cryptographic failures rather than compile errors.

## Test/Build Signals
- Build signals are successful linkage of the Camellia descriptors and profile into `krb5.o` against the CMAC/shash APIs.
- Runtime confidence comes from KRB5 selftests covering Camellia derivation, encryption, and MIC behavior when selftests are enabled.
