# Research: sources/linux/include/crypto/aes-cbc-macs.h

## Purpose
Declares helper contexts and one-shot/streaming helpers for AES-CMAC, AES-XCBC-MAC, and AES-CBC-MAC.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_AES_CBC_MACS_H`. Important data structures/types include `aes_cmac_key`, `aes_cmac_ctx`, `aes_cbcmac_ctx`. Important callable APIs include `aes_cmac_preparekey`, `aes_xcbcmac_preparekey`, `aes_cmac_init`, `aes_cmac_update`, `aes_cmac_final`, `aes_cmac`, `aes_cbcmac_init`, `aes_cbcmac_update`, `aes_cbcmac_final`.

## Control Flow
Users prepare a key, initialize the MAC context, feed data with update helpers, and finalize into an AES block-sized output. One-shot `aes_cmac()` wraps init/update/final.

## Dependencies
Direct includes are `crypto/aes.h`.

## Integration Points
AES library code, crypto hash/MAC implementations, and protocol code needing CBC-derived MACs.

## Risks
MAC correctness depends on exact block padding and subkey preparation. Key lifetime and output buffer size must match the AES block contract.

## Test/Build Signals
Known-answer tests for CMAC/XCBC/CBC-MAC and builds with the AES library enabled validate behavior.
