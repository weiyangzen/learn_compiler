# Research: sources/linux/include/crypto/gcm.h

## Purpose
Defines GCM IV-size constants, authentication/associated-data validators, and direct AES-GCM helper context/functions.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_GCM_H`, `GCM_AES_IV_SIZE`, `GCM_RFC4106_IV_SIZE`, `GCM_RFC4543_IV_SIZE`. Important data structures/types include `aesgcm_ctx`. Important callable APIs include `crypto_gcm_check_authsize`, `crypto_rfc4106_check_authsize`, `crypto_ipsec_check_assoclen`, `aesgcm_expandkey`, `aesgcm_encrypt`, `aesgcm_decrypt`.

## Control Flow
Callers validate tag and associated-data sizes, expand an AES-GCM key, then encrypt or decrypt with nonce, associated data, and tag verification.

## Dependencies
Direct includes are `linux/errno.h`, `crypto/aes.h`, `crypto/gf128hash.h`.

## Integration Points
GCM AEAD implementations, IPsec RFC4106/RFC4543 variants, and AES library users.

## Risks
GCM security depends on nonce uniqueness, valid tag lengths, and exact associated-data length rules.

## Test/Build Signals
AES-GCM known-answer tests, bad-tag tests, and IPsec variant tests are key signals.
