# Research: sources/linux/security/integrity/digsig_asymmetric.c

## Purpose
This file implements asymmetric signature lookup and verification for IMA/EVM signatures, including v3 signatures that sign a hash of structured file identity data.

## Important APIs/data structures
- `request_asymmetric_key()` locates an asymmetric key by key id while consulting the IMA blacklist keyring first.
- `asymmetric_verify()` validates v2-style signatures over supplied digest data.
- `calc_file_id_hash()` builds and hashes `struct ima_file_id` for v3 signature semantics.
- `asymmetric_verify_v3()` transforms the supplied digest through `calc_file_id_hash()` before normal asymmetric verification.

## Control flow
Verification parses a `signature_v2_hdr`, checks length and hash algorithm, looks up the key as `id:%08x`, selects public-key encoding based on the key algorithm, and calls `verify_signature()`. V3 verification first validates the xattr type, hashes `ima_file_id` using the caller's digest and algorithm, then verifies the signature over that derived hash.

## Dependencies
The file depends on asymmetric keys, public key crypto, hash algorithm metadata, blacklist keyring access, and integrity structures for IMA/EVM xattr types.

## Integration points
`digsig.c` dispatches type 2 signatures to `asymmetric_verify()` and type 3 signatures to `asymmetric_verify_v3()`. IMA and EVM appraisal both rely on this for modern xattr signature verification.

## Risks
Unsupported public-key algorithms return `-ENOPKG`. Blacklisted keys are rejected before normal keyring lookup. V3 verification accepts only `IMA_VERITY_DIGSIG`, `EVM_IMA_XATTR_DIGSIG`, and `EVM_XATTR_PORTABLE_DIGSIG`; mismatched types fail early.

## Test/build signals
Build requires asymmetric key and public-key crypto support. Runtime validation is visible through ratelimited unknown-key logs, blacklist rejection logs, and verification return codes from `verify_signature()`.
