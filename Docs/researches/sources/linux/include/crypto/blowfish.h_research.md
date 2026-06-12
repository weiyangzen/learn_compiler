# Research: sources/linux/include/crypto/blowfish.h

## Purpose
Declares Blowfish constants, context storage, and setkey helper.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_BLOWFISH_H`, `BF_BLOCK_SIZE`, `BF_MIN_KEY_SIZE`, `BF_MAX_KEY_SIZE`. Important data structures/types include `bf_ctx`. Important callable APIs include `blowfish_setkey`.

## Control Flow
The setkey routine expands a variable-length key into P-array and S-box state in `bf_ctx`; block encrypt/decrypt implementations consume the prepared context.

## Dependencies
Direct includes are `linux/types.h`, `linux/crypto.h`.

## Integration Points
Legacy block cipher registration and mode wrappers.

## Risks
Blowfish has variable key sizes and large mutable key schedule state; partial initialization or invalid key lengths can break all operations.

## Test/Build Signals
Blowfish known-answer tests and mode tests validate users.
