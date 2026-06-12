# Research: sources/linux/crypto/cmac.c

## Purpose
Implements the `cmac` shash template by wrapping a block cipher child and deriving the CMAC subkeys used for final-block processing.

## Important APIs/Data Structures
- `struct cmac_tfm_ctx`: child `crypto_cipher` plus derived constants buffer.
- `crypto_cmac_digest_setkey()`, `crypto_cmac_digest_init()`, `update()`, `finup()`.
- `cmac_init_tfm()`, `cmac_clone_tfm()`, `cmac_exit_tfm()`, `cmac_create()`.

## Control Flow
Template creation grabs a cipher child, rejects block sizes other than 8 or 16 bytes, sets shash metadata, and registers the instance. `cmac_init_tfm()` spawns the child cipher; `cmac_clone_tfm()` creates a cloned child tfm for duplicate parent transforms.

On `setkey()`, the child cipher is keyed, an all-zero block is encrypted, and the result is multiplied in the appropriate GF(2^64) or GF(2^128) field to derive the two CMAC subkeys stored in `consts[]`. Incremental `update()` processes only full blocks: XOR current state with input block, encrypt, and leave any remainder length to the caller. `finup()` applies the remaining bytes, conditionally appends the CMAC `0x80` padding for partial blocks, XORs the correct subkey (`K1` for full final block, `K2` for padded final block), and encrypts once more to produce the tag.

## Dependencies
- Internal cipher helper APIs from `cipher.c`.
- Crypto API shash template support.

## Integration Points
- Registered as template `cmac`.
- Used by higher-level users needing a keyed hash over block ciphers.

## Risks
- The implementation depends on block-only/final-nonzero flags to enforce caller discipline around buffering.
- Correct GF doubling differs for 64-bit and 128-bit block sizes; adding a new block size would require algorithm changes, not just metadata changes.

## Test/Build Signals
- Module alias `cmac`.
- No local tests; successful template registration is the main signal.
