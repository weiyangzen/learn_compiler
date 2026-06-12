# Research: sources/linux/include/crypto/aes.h

## Purpose
Defines common AES constants, expanded-key structures, architecture-specific key storage, key validation, key expansion, encryption/decryption helpers, and temporary arch exports.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_AES_H`, `AES_MIN_KEY_SIZE`, `AES_MAX_KEY_SIZE`, `AES_KEYSIZE_128`, `AES_KEYSIZE_192`, `AES_KEYSIZE_256`, `AES_BLOCK_SIZE`, `AES_MAX_KEYLENGTH`, `AES_MAX_KEYLENGTH_U32`. Important data structures/types include `p8_aes_key`, `aes_enckey_arch`, `aes_invkey_arch`, `aes_enckey`, `aes_key`, `crypto_aes_ctx`. Important callable APIs include `__aligned`, `aes_check_keylen`, `aes_expandkey`, `ce_aes_expandkey`, `neon_aes_ecb_encrypt`, `neon_aes_ecb_decrypt`, `neon_aes_cbc_encrypt`, `neon_aes_cbc_decrypt`, `neon_aes_cbc_cts_encrypt`, `neon_aes_cbc_cts_decrypt`, `neon_aes_ctr_encrypt`, `neon_aes_xctr_encrypt`, `neon_aes_xts_encrypt`, `neon_aes_xts_decrypt`, `neon_aes_essiv_cbc_encrypt`, `neon_aes_essiv_cbc_decrypt`.

## Control Flow
Users validate a 128/192/256-bit key, expand it into `crypto_aes_ctx`, `aes_enckey`, or `aes_key`, then pass prepared keys to block or mode implementations. Architecture unions select optimized key formats at compile time.

## Dependencies
Direct includes are `linux/types.h`, `linux/crypto.h`. Configuration-sensitive paths mention `CONFIG_CRYPTO_LIB_AES_ARCH`, `CONFIG_PPC`, `CONFIG_SPE`, `CONFIG_S390`, `CONFIG_SPARC64`, `CONFIG_ARM64`.

## Integration Points
Core AES library users, block modes, AEAD modes, CMAC, arch accelerated crypto, and legacy `crypto_aes_ctx` users.

## Risks
The key structures have alignment and format contracts with assembly. Moving fields or mixing expanded-key formats can break accelerated implementations.

## Test/Build Signals
AES known-answer tests, mode tests, and architecture accelerated/fallback build coverage are required signals.
