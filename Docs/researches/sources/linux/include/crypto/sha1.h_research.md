# Research: sources/linux/include/crypto/sha1.h

## Purpose
This header defines SHA-1 and HMAC-SHA1 constants, state structures, and direct helper APIs.

## Important APIs and Data Structures
Constants define digest, block, and state sizes plus initial hash words. `struct sha1_state`, `struct sha1_block_state`, and `struct sha1_ctx` hold incremental hash state. `struct hmac_sha1_key` and `struct hmac_sha1_ctx` hold prepared HMAC pads and active state. APIs include init/update/final/one-shot SHA-1 and HMAC-SHA1 helpers.

## Control Flow
SHA-1 callers initialize, update, and finalize or use one-shot hashing. HMAC callers prepare a key or use raw-key initialization, update message bytes, then finalize a MAC.

## Dependencies
The header depends on Linux integer types.

## Integration Points
Legacy authentication protocols, Kerberos, key fingerprints, and crypto tests use these direct helpers where allocating a shash would be unnecessary or too heavy.

## Risks
SHA-1 is collision-broken and should be limited to legacy compatibility or HMAC contexts where still required. Callers must not treat SHA-1 as modern collision-resistant hashing.

## Test and Build Signals
Signals include SHA-1 and HMAC-SHA1 known-answer tests, zero-message digest checks, one-shot versus incremental equivalence, and builds of legacy consumers.
