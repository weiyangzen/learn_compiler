# Research: sources/linux/include/crypto/cast5.h

## Purpose
Declares CAST5 constants, key schedule context, setkey, and internal block encrypt/decrypt helpers.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_CAST5_H`, `CAST5_BLOCK_SIZE`, `CAST5_MIN_KEY_SIZE`, `CAST5_MAX_KEY_SIZE`. Important data structures/types include `cast5_ctx`. Important callable APIs include `cast5_setkey`, `__cast5_encrypt`, `__cast5_decrypt`.

## Control Flow
Setkey fills mask and rotation subkeys, then internal block helpers operate on one 8-byte block.

## Dependencies
Direct includes are `linux/types.h`, `linux/crypto.h`, `crypto/cast_common.h`.

## Integration Points
CAST5 cipher provider and mode wrappers.

## Risks
Key length controls round count and schedule contents. Errors show up only as ciphertext mismatches.

## Test/Build Signals
CAST5 known-answer tests and crypto manager selftests are the signals.
