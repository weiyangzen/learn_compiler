# Research: sources/linux/include/crypto/sm4.h

## Purpose
This header defines SM4 block cipher constants, context, key schedule tables, key expansion, and block encryption/decryption helper.

## Important APIs and Data Structures
Constants define 16-byte key and block sizes and 32 round-key words. `struct sm4_ctx` stores encryption and decryption round keys. Extern tables include FK, CK, and S-box arrays. APIs include `sm4_expandkey()` and `sm4_crypt_block()`.

## Control Flow
Providers expand a 16-byte key into encryption and decryption round keys, then process 16-byte blocks with the selected round-key array.

## Dependencies
The header depends on Linux integer and crypto transform types.

## Integration Points
SM4 ECB/CBC/CTR/XTS and architecture-accelerated implementations use this common key schedule and block operation contract.

## Risks
Only exact 16-byte keys are valid. Round-key order must distinguish encryption and decryption. Table-based implementations can have side-channel considerations depending on architecture.

## Test and Build Signals
Signals include SM4 known-answer tests, encrypt/decrypt inverse checks, key length rejection, and mode tests for SM4-based skciphers.
