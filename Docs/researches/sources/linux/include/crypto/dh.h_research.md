# Research: sources/linux/include/crypto/dh.h

## Purpose
Declares Diffie-Hellman parameter storage and encode/decode helpers for the kernel crypto KPP interface.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_DH_`. Important data structures/types include `dh`. Important callable APIs include `crypto_dh_key_len`, `crypto_dh_encode_key`, `crypto_dh_decode_key`, `__crypto_dh_decode_key`.

## Control Flow
Callers compute serialized key length, encode generator/prime/private/public parameters, or decode a packed key blob into `struct dh`.

## Dependencies
No direct includes are required; the file is intentionally minimal and depends mainly on include order and guard semantics.

## Integration Points
DH key agreement implementations and KPP users.

## Risks
Integer buffer lengths and parameter validation are critical. Malformed primes or truncated keys can lead to failed or insecure exchanges.

## Test/Build Signals
DH encode/decode tests and KPP known-answer tests validate behavior.
