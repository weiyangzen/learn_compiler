# Research: sources/linux/lib/crypto/arm64/aes.h

## Purpose

This header is the arm64 AES architecture layer. It provides key expansion, single-block encryption/decryption dispatch, internal mode symbol exports, and feature initialization for ASIMD and AES Crypto Extensions.

## Important APIs/Data Structures

It defines `struct aes_block`, static keys `have_neon` and `have_aes`, declarations for scalar and CE block primitives, and `neon_aes_mac_update()`. Important functions include `aes_expandkey_arm64()`, `aes_preparekey_arch()`, `ce_aes_expandkey()`, `aes_encrypt_arch()`, `aes_decrypt_arch()`, `aes_cbcmac_blocks_arch()`, and `aes_mod_init_arch()`.

## Control Flow

Key expansion uses CE S-box helpers when AES instructions and SIMD are usable; otherwise it falls back to generic expansion. Encryption/decryption dispatch to CE inside `scoped_ksimd()` when available, otherwise to scalar arm64 functions. CBC-MAC dispatch chooses CE or NEON mode helpers under ASIMD. Initialization enables static keys from `cpu_have_named_feature(ASIMD)` and `cpu_have_named_feature(AES)`.

## Dependencies

Dependencies include `<asm/neon.h>`, `<asm/simd.h>`, `<linux/unaligned.h>`, `<linux/cpufeature.h>`, generic AES structs, static keys, and exported mode symbols from the assembly files.

## Integration Points

This header connects generic AES library hooks to arm64 scalar, NEON, and CE implementations. It also exports transitional `ce_aes_expandkey()` and internal mode symbols for other crypto modules.

## Risks

Key schedule compatibility across scalar, CE, and mode implementations is critical. SIMD gating errors can corrupt kernel vector state. Exported internal symbols are a compatibility surface for other crypto code.

## Test and Build Signals

Signals include AES key expansion tests, encrypt/decrypt known-answer tests, CBC-MAC tests, module export resolution, and builds with relevant AES mode configs both built-in and modular.
