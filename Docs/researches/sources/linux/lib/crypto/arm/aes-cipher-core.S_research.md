# Research: sources/linux/lib/crypto/arm/aes-cipher-core.S

## Purpose
This ARM assembly file implements scalar AES block encryption and decryption using lookup tables. It is the ARM-specific block transform used by the AES library when architecture acceleration is enabled.

## Important APIs/data structures
The exported entry points are `__aes_arm_encrypt(const u32 rk[], int rounds, const u8 in[AES_BLOCK_SIZE], u8 out[AES_BLOCK_SIZE])` and `__aes_arm_decrypt(const u32 inv_rk[], int rounds, const u8 in[AES_BLOCK_SIZE], u8 out[AES_BLOCK_SIZE])`. It consumes `aes_enc_tab`, `aes_dec_tab`, and `crypto_aes_inv_sbox` tables defined by `aes.c`.

## Control flow
The shared `do_crypt` macro loads the initial round key and input words, applies endian fixups, XORs the first key, disables interrupts, prefetches the active AES table into L1 cache, and runs the requested number of rounds through `fround` or `iround`. The final round can switch to byte-table lookups, re-enable interrupts, apply endian fixups, and store the block.

## Dependencies
It depends on ARM assembler helpers, `linux/linkage.h`, `asm/cache.h`, AES tables from `aes.c`, and `__LINUX_ARM_ARCH__` to choose instruction sequences.

## Integration points
`arm/aes.h` declares these functions and wraps them for alignment handling. `aes.c` includes that header under `CONFIG_CRYPTO_LIB_AES_ARCH`.

## Risks
This table-based implementation is timing-sensitive; interrupt disabling plus prefetching is a mitigation, not a complete constant-time guarantee. Misaligned inputs are not handled here and must be managed by the wrapper. Table symbol linkage must match generic AES exports.

## Test/build signals
Build signals include successful ARM assembly under ARMv6/ARMv7 and big-endian configurations. Runtime tests should use AES known-answer vectors, aligned and misaligned buffer wrappers, encryption and decryption, and all key sizes.
