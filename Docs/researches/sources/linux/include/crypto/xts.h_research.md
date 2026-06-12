# Research: sources/linux/include/crypto/xts.h

## Purpose
This header defines the XTS block size and a key verification helper for XTS-mode skcipher implementations.

## Important APIs and Data Structures
`XTS_BLOCK_SIZE` is 16 bytes. `xts_verify_key()` validates an XTS key for a skcipher transform, including FIPS constraints and key-half rules.

## Control Flow
XTS setkey paths call `xts_verify_key()` before installing the key. The helper checks key length and rejects configurations that violate XTS security policy, such as duplicate key halves under FIPS-relevant rules.

## Dependencies
The header depends on b128 operations, internal skcipher APIs, and FIPS state.

## Integration Points
AES-XTS and other XTS template implementations use this helper to share key validation behavior before delegating to child cipher setkey routines.

## Risks
XTS requires two independent keys; accepting identical halves weakens security. The helper must be called before a provider programs hardware or child transforms.

## Test and Build Signals
Signals include XTS known-answer tests, invalid key length tests, identical-half rejection tests, FIPS-mode coverage, and builds of XTS skcipher templates.
