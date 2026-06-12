# Research: sources/linux/lib/crypto/arm64/aes-ce-core.S

## Purpose

This arm64 assembly file implements single-block AES primitive operations using the ARMv8 AES Crypto Extension. It is the core used by higher-level AES dispatch and key expansion helpers.

## Important APIs/Data Structures

The exported functions are `__aes_ce_encrypt()`, `__aes_ce_decrypt()`, `__aes_ce_sub()`, and `__aes_ce_invert()`. They consume expanded round keys in kernel AES layout and operate on one 16-byte block or one substitution word. Vector registers hold the block, round key, and transformed result.

## Control Flow

Encrypt and decrypt load the input block and first round key, iterate over round keys using `aese`/`aesmc` or `aesd`/`aesimc`, apply the final key xor, and store the result. `__aes_ce_sub()` runs one AES round to compute an S-box substitution for key expansion. `__aes_ce_invert()` applies inverse MixColumns to a round key block.

## Dependencies

It depends on `<linux/linkage.h>`, `<asm/assembler.h>`, and assembler support for AES instructions. Runtime callers must have checked AES feature availability and SIMD usability.

## Integration Points

`sources/linux/lib/crypto/arm64/aes.h` declares these functions. The key expansion path uses `__aes_ce_sub()` and `__aes_ce_invert()`, while block encryption/decryption wrappers call `__aes_ce_encrypt()` and `__aes_ce_decrypt()` inside `scoped_ksimd()`.

## Risks

Round-count handling, key pointer advancement, and final-round semantics are critical. Executing these instructions without the AES feature or outside an allowed SIMD section is unsafe.

## Test and Build Signals

Signals include successful arm64 assembly, AES ECB known-answer vectors for 128/192/256-bit keys, key expansion parity with generic AES, and fallback behaviour on systems without AES instructions.
