# Research: sources/linux/include/crypto/authenc.h

## Purpose
Defines authenc/krb5enc key parsing structures and extraction helpers for combined authentication-encryption templates.

## Important APIs/Data Structures
Important macros/constants include `_CRYPTO_AUTHENC_H`. Important data structures/types include `crypto_authenc_key_param`, `crypto_authenc_keys`. Important callable APIs include `crypto_authenc_extractkeys`, `crypto_krb5enc_extractkeys`.

## Control Flow
Template code receives a packed key parameter, extracts authentication and encryption key slices into `crypto_authenc_keys`, and passes them to child algorithms.

## Dependencies
Direct includes are `linux/types.h`.

## Integration Points
AEAD authenc compositions such as `authenc(hmac(...), cbc(...))` and Kerberos encryption wrappers.

## Risks
Packed key parsing is length-sensitive. Bad offsets can swap or truncate child keys and lead to authentication failures.

## Test/Build Signals
Authenc template selftests and malformed-key tests are the main signals.
