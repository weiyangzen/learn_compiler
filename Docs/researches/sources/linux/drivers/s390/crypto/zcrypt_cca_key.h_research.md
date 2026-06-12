# Research: sources/linux/drivers/s390/crypto/zcrypt_cca_key.h

## Purpose

This header defines CCA RSA key-token layout helpers used to build type 6 AP messages for RSA modular exponentiation and CRT operations. It maps user-provided RSA key components into CCA public or private CRT token structures embedded in a type 6 key block.

## Important APIs/Data Structures

The header defines packed CCA structures: `struct t6_keyblock_hdr`, `struct cca_token_hdr`, `struct cca_public_sec`, and `struct cca_pvt_ext_crt_sec`. Constants identify extended CCA token headers, private usage flags, private section ID, and clear-key CRT section format.

The two inline builders are `zcrypt_type6_mex_key_en()` for RSA modular exponentiation public-key fields and `zcrypt_type6_crt_key()` for private CRT key tokens.

## Control Flow

`zcrypt_type6_mex_key_en()` first guards against `inputdatalength > 512`, zeroes the destination key block, seeds static public header and section fields, copies exponent and modulus from user pointers, fills bit and byte lengths, computes section and token lengths, fills type 6 block lengths, and returns the total key area size.

`zcrypt_type6_crt_key()` performs the same input length guard, computes short and long component lengths plus padding, fills type 6 and CCA token/private-section metadata, copies CRT components `p`, `q`, `dp`, `dq`, and `u` from user pointers, writes an all-ones modulus placeholder, appends a public section with exponent 65537, and returns the final size.

## Dependencies

The helpers depend on the zcrypt userspace ABI structs `struct ica_rsa_modexpo` and `struct ica_rsa_modexpo_crt`, Linux user-copy routines, and callers that provide a destination buffer large enough for the computed token. They are header-only so message-type code can inline token construction.

## Integration Points

The functions are intended for zcrypt type 6 message builders. `zcrypt_api.c` dispatches RSA requests to queue operation callbacks; those callbacks can use these helpers to convert userspace RSA parameters into CCA key-token payloads before sending AP messages.

## Risks

The helpers copy directly from user pointers and return `-EFAULT` on copy failures. The 512-byte guard prevents oversized inputs but destination buffer sizing is delegated to callers. Length arithmetic and packed layout must match CCA firmware expectations exactly. CRT padding and placeholder modulus construction are format-sensitive and should not be changed casually.

## Test/Build Signals

Build coverage requires the zcrypt ABI RSA structs and user-copy declarations. Unit-style validation should cover 1K, 2K, and 4K RSA sizes, the `inputdatalength > 512` rejection, user-copy fault handling, returned size calculations, token length fields, public exponent encoding, CRT component ordering, and pad length alignment.
