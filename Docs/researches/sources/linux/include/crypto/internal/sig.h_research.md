# Research: sources/linux/include/crypto/internal/sig.h

## Purpose
This header provides internal support for signature algorithm providers and templates, including registration, instances, spawns, and transform context access.

## Important APIs and Data Structures
`struct sig_instance` embeds a crypto instance and `struct sig_alg`. `struct crypto_sig_spawn` stores child algorithm spawn state. Helpers expose transform context, instance conversion, spawned transform allocation, spawn algorithm access, and instance private data.

## Control Flow
Providers register `struct sig_alg` objects with `crypto_register_sig()`. Templates grab child signature algorithms, allocate child transforms, register wrapped instances, and drop spawns during teardown.

## Dependencies
The header depends on `crypto/algapi.h` and the public signature API.

## Integration Points
ML-DSA, RSA signature wrappers, public-key verification, and asymmetric key code can use signature transforms through the public API while providers use this internal registration surface.

## Risks
Signature algorithms often have strict key, digest, and signature sizes. Template wrappers must preserve max-size and digest-size semantics and must avoid confusing raw-data signing with hash signing.

## Test and Build Signals
Signals include signature algorithm registration, sign/verify vectors, invalid signature rejection, key size checks, and builds of template-based signature algorithms.
