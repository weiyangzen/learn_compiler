# Research: sources/linux/lib/crypto/aes.c

## Purpose
This file implements the core AES library, including generic key expansion, generic block encryption/decryption, optional architecture dispatch, exported AES key APIs, AES-CMAC/XCBC/CBC-MAC helpers, and a FIPS CMAC self-test hook.

## Important APIs/data structures
Exported symbols include `crypto_aes_sbox`, `crypto_aes_inv_sbox`, `aes_enc_tab`, `aes_dec_tab`, `aes_expandkey()`, `aes_preparekey()`, `aes_prepareenckey()`, `aes_encrypt()`, `aes_decrypt()`, `aes_cmac_preparekey()`, `aes_xcbcmac_preparekey()`, `aes_cmac_update()`, `aes_cmac_final()`, `aes_cbcmac_update()`, and `aes_cbcmac_final()`. Key data structures come from `<crypto/aes.h>` and include AES encryption, full AES, CMAC, and CBC-MAC contexts.

## Control flow
Generic key expansion validates key length, derives encryption round keys, and optionally derives inverse decryption round keys. Generic encryption and decryption load input words, prefetch T-tables, execute round transformations, and write final-round output. If `CONFIG_CRYPTO_LIB_AES_ARCH` is enabled, `aes.h` supplies arch wrappers. MAC update functions buffer partial blocks, delay final-block encryption where required, and finalizers apply CMAC subkeys or CBC-MAC final encryption.

## Dependencies
The file depends on crypto utility XOR helpers, unaligned access helpers, cacheline constants, FIPS data, and optional architecture include `"aes.h"` selected via `-I$(src)/$(SRCARCH)`.

## Integration points
AES-CFB and AES-GCM consume `aes_prepareenckey()` and `aes_encrypt()`. ARM integration is supplied by `arm/aes.h` and `arm/aes-cipher-core.S`.

## Risks
Generic table-based AES is only partially hardened by prefetching and is not equivalent to hardware constant-time AES. Partial-block MAC logic is subtle because CMAC must know whether the last block is complete. FIPS boot-time panic behavior is intentional but high impact.

## Test/build signals
Build with and without `CONFIG_CRYPTO_LIB_AES_ARCH` and `CONFIG_CRYPTO_LIB_AES_CBC_MACS`. Runtime signals include KUnit/full crypto tests, FIPS CMAC self-test success, AES known-answer vectors, and in-place mode consumers.
