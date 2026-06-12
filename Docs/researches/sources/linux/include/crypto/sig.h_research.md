# Research: sources/linux/include/crypto/sig.h

## Purpose
This public header defines the kernel crypto signature API for signing, verifying, key setup, and querying signature algorithm sizes.

## Important APIs and Data Structures
`struct crypto_sig` wraps a crypto transform. `struct sig_alg` defines sign, verify, set public key, set private key, keysize, digestsize, maxsize, init, and exit callbacks. Public helpers allocate/free signature transforms, query sizes, sign, verify, and set keys.

## Control Flow
Consumers allocate a signature transform, set public or private key material, query buffer sizes, and call sign or verify with source data and signature buffers. Operations dispatch to the provider’s `sig_alg` callbacks through the transform.

## Dependencies
The header depends on Linux crypto core types.

## Integration Points
Public-key verification, post-quantum signature implementations, and asymmetric key code use this API when a signature algorithm is exposed as a crypto transform rather than an akcipher operation.

## Risks
Sign and verify APIs depend on algorithm-specific interpretation of source data, digest size, and encoding. Callers must allocate signature buffers according to `crypto_sig_maxsize()` and validate key setup errors before operation.

## Test and Build Signals
Signals include sign/verify known-answer tests, key setup failure paths, max-size and digest-size query tests, and builds of signature providers and templates.
