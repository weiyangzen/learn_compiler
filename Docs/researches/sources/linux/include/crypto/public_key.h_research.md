# Research: sources/linux/include/crypto/public_key.h

## Purpose
This header defines the asymmetric public-key subtype payloads, signature payloads, keyring restriction helpers, and signature verification entry points.

## Important APIs and Data Structures
`struct public_key` stores key bytes, algorithm OID, parameters, private-key flag, ID type, public-key algorithm name, and key extension flags. `struct public_key_signature` stores signer key IDs, signature bytes, message or digest bytes, algorithm names, encoding, and ownership flags. APIs free these structures, restrict keyring links by signature/CA/digital signature, query asymmetric keys, and verify signatures.

## Control Flow
Parsers create `public_key` and `public_key_signature` objects from certificates or signature containers. Verification code looks up trusted keys, applies keyring restrictions, queries key capabilities, and calls `verify_signature()` or `public_key_verify_signature()` depending on object type and configuration.

## Dependencies
The header depends on errno, keyctl/keyring types, OID registry values, and asymmetric key subsystem types.

## Integration Points
X.509, PKCS#7, module signing, firmware signing, and trusted keyring management use this interface to represent keys and signatures uniformly.

## Risks
Configuration stubs can return permissive success for some restriction helpers when asymmetric key support is unreachable, so callers must understand build-time behavior. Key usage flags must be interpreted correctly to avoid trusting an inappropriate certificate. Ownership of `sig->m` depends on `m_free`.

## Test and Build Signals
Signals include public-key signature verification tests, keyring restriction tests, certificate usage flag checks, build variants with asymmetric key configs disabled, and leak-free freeing of parsed key/signature objects.
