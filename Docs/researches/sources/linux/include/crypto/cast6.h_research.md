# Research: sources/linux/include/crypto/cast6.h

## Purpose
Declares CAST6 constants, key schedule context, setkey, and internal block encrypt/decrypt helpers.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_CAST6_H`, `CAST6_BLOCK_SIZE`, `CAST6_MIN_KEY_SIZE`, `CAST6_MAX_KEY_SIZE`. Important data structures/types include `cast6_ctx`. Important callable APIs include `__cast6_setkey`, `cast6_setkey`, `__cast6_encrypt`, `__cast6_decrypt`.

## Control Flow
Setkey expands key material into round subkeys; encrypt/decrypt helpers transform 16-byte blocks using the prepared context.

## Dependencies
Direct includes are `linux/types.h`, `linux/crypto.h`, `crypto/cast_common.h`.

## Integration Points
CAST6 cipher provider and mode wrappers.

## Risks
Round-key order and endian conversion are the main correctness risks.

## Test/Build Signals
CAST6 known-answer tests and mode selftests validate behavior.
