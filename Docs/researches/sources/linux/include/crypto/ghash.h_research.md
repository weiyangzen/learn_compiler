# Research: sources/linux/include/crypto/ghash.h

## Purpose
Defines GHASH block and digest sizes.

## Important APIs/Data Structures
Important macros/constants include `__CRYPTO_GHASH_H__`, `GHASH_BLOCK_SIZE`, `GHASH_DIGEST_SIZE`.

## Control Flow
There is no runtime flow; GHASH and GCM code consume the constants for buffer sizing and API metadata.

## Dependencies
No direct includes are required; the file is intentionally minimal and depends mainly on include order and guard semantics.

## Integration Points
GHASH, GF128 hash helpers, and GCM AEAD code.

## Risks
Changing these constants would break the GHASH ABI and every GCM tag calculation.

## Test/Build Signals
GCM/GHASH known-answer tests cover this header.
