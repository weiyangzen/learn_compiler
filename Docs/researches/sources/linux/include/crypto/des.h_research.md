# Research: sources/linux/include/crypto/des.h

## Purpose
Declares DES and 3DES constants, expanded-key contexts, encrypt/decrypt helpers, and key expansion routines.

## Important APIs/Data Structures
Important macros/constants include `__CRYPTO_DES_H`, `DES_KEY_SIZE`, `DES_EXPKEY_WORDS`, `DES_BLOCK_SIZE`, `DES3_EDE_KEY_SIZE`, `DES3_EDE_EXPKEY_WORDS`, `DES3_EDE_BLOCK_SIZE`. Important data structures/types include `des_ctx`, `des3_ede_ctx`. Important callable APIs include `des_encrypt`, `des_decrypt`, `des3_ede_encrypt`, `des3_ede_decrypt`, `des_expand_key`, `des3_ede_expand_key`.

## Control Flow
Users expand single DES or 3DES-EDE keys, then encrypt/decrypt 8-byte blocks with the prepared key schedule.

## Dependencies
Direct includes are `linux/types.h`.

## Integration Points
Legacy DES/3DES cipher providers and mode wrappers.

## Risks
Weak-key detection, parity/security assumptions, and 3DES key schedule ordering are correctness and policy risks.

## Test/Build Signals
DES/3DES known-answer and weak-key tests validate behavior.
