# Research: sources/linux/include/crypto/ecdh.h

## Purpose
Declares ECDH parameter serialization helpers and NIST curve identifiers.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_ECDH_`, `ECC_CURVE_NIST_P192`, `ECC_CURVE_NIST_P256`, `ECC_CURVE_NIST_P384`, `ECC_CURVE_NIST_P521`. Important data structures/types include `ecdh`. Important callable APIs include `crypto_ecdh_key_len`, `crypto_ecdh_encode_key`, `crypto_ecdh_decode_key`.

## Control Flow
Callers encode curve id, key material, and key size into a packed blob or decode it into `struct ecdh` before handing it to KPP/ECDH implementations.

## Dependencies
No direct includes are required; the file is intentionally minimal and depends mainly on include order and guard semantics.

## Integration Points
ECDH KPP algorithm code and users that pass keys through the crypto API.

## Risks
Curve id mismatches, private-key length errors, or malformed buffers can break negotiation or weaken validation.

## Test/Build Signals
ECDH encode/decode and shared-secret known-answer tests validate this contract.
