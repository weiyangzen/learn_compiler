# Research: sources/linux/include/crypto/aria.h

## Purpose
Defines ARIA block cipher constants, context, round-key helper transforms, and setkey/encrypt/decrypt prototypes.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_ARIA_H`, `ARIA_MIN_KEY_SIZE`, `ARIA_MAX_KEY_SIZE`, `ARIA_BLOCK_SIZE`, `ARIA_MAX_RD_KEYS`, `ARIA_RD_KEY_WORDS`. Important data structures/types include `aria_ctx`. Important callable APIs include `rotl32`, `rotr32`, `bswap32`, `get_u8`, `make_u32`, `aria_m`, `aria_sbox_layer1_with_pre_diff`, `aria_sbox_layer2_with_pre_diff`, `aria_diff_word`, `aria_diff_byte`, `aria_add_round_key`, `aria_subst_diff_odd`, `aria_subst_diff_even`, `aria_gsrk`, `aria_encrypt`, `aria_decrypt`.

## Control Flow
Setkey derives encryption/decryption round keys into `aria_ctx`; block operations apply round-key addition, S-box layers, diffusion, and final substitution helpers on 16-byte blocks.

## Dependencies
Direct includes are `crypto/algapi.h`, `linux/module.h`, `linux/init.h`, `linux/types.h`, `linux/errno.h`, `asm/byteorder.h`.

## Integration Points
ARIA crypto algorithm providers and mode wrappers in the Linux crypto API.

## Risks
Inline transformations are bit-precise. Endian conversion or round-key ordering mistakes produce silent ciphertext mismatches.

## Test/Build Signals
ARIA known-answer tests for 128/192/256-bit keys and mode selftests validate this header.
