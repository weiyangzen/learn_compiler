# Research: sources/linux/include/crypto/internal/rsa.h

## Purpose
This header defines RSA key parsing state and helper functions for configuring child akcipher transforms, plus declarations for RSA padding/signature templates.

## Important APIs and Data Structures
`struct rsa_key` stores modulus, public exponent, private exponent, primes, CRT exponents, coefficient, and their lengths. `rsa_parse_pub_key()` and `rsa_parse_priv_key()` decode key blobs. `rsa_set_key()` parses a key and passes it to a child akcipher. Template declarations include `rsa_pkcs1pad_tmpl` and `rsassa_pkcs1_tmpl`.

## Control Flow
Setkey paths choose public or private parsing, populate `struct rsa_key`, and call the child algorithm’s setkey callback. Padding templates wrap the raw RSA primitive to implement PKCS#1 encryption or RSASSA behavior.

## Dependencies
The header depends on Linux integer types and public akcipher APIs.

## Integration Points
RSA providers, PKCS#1 padding templates, public-key verification, and asymmetric key parsers use this header to translate encoded key material into crypto API operations.

## Risks
Malformed ASN.1/key blobs, inconsistent component lengths, missing CRT fields, and public/private key confusion can cause verification failures or security issues. The inline `rsa_set_key()` must propagate parser and child errors exactly.

## Test and Build Signals
Signals include RSA public/private key parsing tests, PKCS#1 padding self-tests, signature verification vectors, and negative tests for malformed or undersized key material.
