# Research: sources/linux/include/crypto/md5.h

## Purpose
This header defines MD5 and HMAC-MD5 state structures, constants, and one-shot/incremental helper APIs.

## Important APIs and Data Structures
Constants include digest, block, word, and exported state sizes plus initial hash words. `struct md5_state`, `struct md5_block_state`, and `struct md5_ctx` hold incremental hash state. `struct hmac_md5_key` and `struct hmac_md5_ctx` store prepared HMAC pads and active state. APIs include init/update/final/one-shot MD5 and HMAC-MD5 helpers.

## Control Flow
MD5 users initialize context, update with bytes, and finalize into a 16-byte digest, or call the one-shot helper. HMAC users prepare or pass a raw key, initialize inner/outer state, update message bytes, and finalize the MAC.

## Dependencies
The header depends on crypto hash declarations and Linux integer types.

## Integration Points
Legacy protocol code, Kerberos checksum variants, and crypto self-tests may use these direct helpers instead of allocating crypto transforms.

## Risks
MD5 is cryptographically broken for collision resistance, so use must be limited to legacy compatibility or HMAC contexts where still explicitly required. State sizes and zero-message hash constants must match exported/imported hash behavior.

## Test and Build Signals
Signals include MD5 and HMAC-MD5 known-answer tests, zero-message digest checks, incremental versus one-shot equivalence, and builds of legacy protocol consumers.
