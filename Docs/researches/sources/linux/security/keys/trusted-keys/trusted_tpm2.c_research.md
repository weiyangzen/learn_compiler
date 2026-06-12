# Research: sources/linux/security/keys/trusted-keys/trusted_tpm2.c

## Purpose
Implements TPM 2 trusted-key sealing and unsealing helpers plus ASN.1 encoding/decoding of TPM 2 sealed blobs. It is used by the TPM provider in `trusted_tpm1.c` when the detected chip is TPM 2.

## Important APIs and Data Structures
- `tpm2_key_encode()` wraps TPM private/public blobs and parent handle into an ASN.1 `TPMSealedData` structure.
- `tpm2_key_decode()` decodes ASN.1 blobs and falls back to old raw format in callers when decoding fails.
- ASN.1 callbacks `tpm2_key_parent()`, `tpm2_key_type()`, `tpm2_key_pub()`, and `tpm2_key_priv()` populate `struct tpm2_key_context`.
- `tpm2_seal_trusted()` creates a TPM 2 keyed-hash object containing the sensitive key.
- `tpm2_unseal_trusted()` loads the blob, unseals it, and flushes the transient handle.

## Control Flow
Sealing validates the requested hash and parent handle, starts an auth session, builds `TPM2_CC_CREATE` with sensitive data and public keyed-hash parameters, fills HMAC session data, transmits, validates response HMAC, then ASN.1-encodes the returned private/public blob into `payload->blob`. Unsealing decodes the ASN.1 blob or marks old format, loads it with `TPM2_CC_LOAD`, derives migratable state from object attributes, then sends `TPM2_CC_UNSEAL` with either HMAC or policy-session auth and copies returned key bytes.

## Dependencies
Depends on TPM 2 command helpers, ASN.1 encoder/decoder, OID registry, generated `tpm2key.asn1.h`, unaligned access helpers, and trusted-key TPM option structures.

## Integration Points
Called only through the TPM provider in `trusted_tpm1.c`. The encoded blob format is what `trusted_read()` exposes and what later `load` commands consume.

## Risks
The policy-session path has an explicit FIXME: externally generated policy sessions may require plaintext password transmission because the kernel lacks nonce state. Blob parsing must defend against malformed lengths and old-format ambiguity. ASN.1 scratch space and payload blob size checks are critical for bounds safety.

## Test/Build Signals
Requires TPM 2 support and generated ASN.1 decoder files. Tests should cover ASN.1 round trip, old raw blob loading, invalid parent handle, unsupported hash, policy digest/handle options, authenticated unseal failure, and transient handle flush after unseal.
