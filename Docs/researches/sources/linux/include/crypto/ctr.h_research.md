# Research: sources/linux/include/crypto/ctr.h

## Purpose
Defines nonce, IV, and block-size constants for the RFC3686 CTR mode wrapper.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_CTR_H`, `CTR_RFC3686_NONCE_SIZE`, `CTR_RFC3686_IV_SIZE`, `CTR_RFC3686_BLOCK_SIZE`.

## Control Flow
No runtime flow exists in the header; mode code uses these constants to lay out nonce and IV material.

## Dependencies
No direct includes are required; the file is intentionally minimal and depends mainly on include order and guard semantics.

## Integration Points
CTR mode template and IPsec-style RFC3686 users.

## Risks
Nonce/IV sizing errors can reuse counter streams, which is catastrophic for CTR.

## Test/Build Signals
CTR/RFC3686 known-answer tests validate the constants.
