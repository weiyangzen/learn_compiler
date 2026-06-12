# Research: sources/linux/include/crypto/pkcs7.h

## Purpose
This header declares the PKCS#7 parser, verifier, trust validator, detached-data support, and digest extraction APIs used by kernel signature verification.

## Important APIs and Data Structures
`struct pkcs7_message` is opaque to callers. APIs include `pkcs7_parse_message()`, `pkcs7_free_message()`, `pkcs7_get_content_data()`, `pkcs7_validate_trust()`, `pkcs7_verify()`, `pkcs7_supply_detached_data()`, and `pkcs7_get_digest()`.

## Control Flow
Callers parse DER-encoded PKCS#7 data, optionally attach detached content, verify signatures for a specified usage, validate the signer chain against a trust keyring, and retrieve content or digest data. The parsed message must be freed after use.

## Dependencies
The header depends on Linux verification usage enums, hash algorithm identifiers, and public-key definitions.

## Integration Points
Module signing, firmware verification, key loading, and other asymmetric verification paths use PKCS#7 messages to carry signatures and certificates.

## Risks
Parser robustness is critical because input is often untrusted. Trust validation must use the intended keyring and usage, and detached data must be supplied before verification when required. Opaque message lifetime must be respected.

## Test and Build Signals
Signals include valid and invalid PKCS#7 signature tests, detached-data verification, trust-chain failures, digest extraction checks, and builds with asymmetric key support.
