# Research: sources/linux/include/linux/turris-signing-key.h

## Purpose
This header declares a key subtype interface for Turris signing keys, exposing public-key retrieval and signing callbacks.

## Important APIs/data structures
- `struct turris_signing_key_subtype` contains a subtype name, signature size, and callbacks.
- `get_public_key()` returns the public key material from a `struct key`.
- `sign()` signs a message into a caller-provided signature buffer.

## Control flow
Key users identify a Turris signing-key subtype, retrieve public key data when needed, and invoke the signing callback with message data and output storage sized according to `signature_size`.

## Dependencies
The header includes key-management and type definitions, and forward-declares `struct device`.

## Integration points
It integrates Linux keyring objects with Turris-specific authentication, firmware, or board-management code that needs signing operations.

## Risks
Callback implementations must enforce key lifetime, message length expectations, and signature buffer sizing. Public-key pointers must have a clear lifetime tied to the key object. Signing APIs are security-sensitive and should not expose private key material.

## Test/build signals
Signals include subtype users compiling, public-key retrieval returning stable data, signatures matching expected size, and verification of generated signatures by the corresponding public key.
