# Research: sources/linux/include/crypto/internal/kpp.h

## Purpose
This internal header supports key-agreement primitive providers and templates, including KPP instances, spawns, request context helpers, registration, and child transform access.

## Important APIs and Data Structures
`struct kpp_instance` embeds a crypto instance and `struct kpp_alg`. `struct crypto_kpp_spawn` stores child spawn data. Helpers expose request and transform contexts, DMA-aligned contexts, instance context, algorithm names, request-size setters, spawned algorithms, and spawned transforms.

## Control Flow
KPP providers register algorithms with `crypto_register_kpp()`. Templates grab child KPP algorithms, create instances, set request sizes, and use spawn helpers to allocate transforms. Requests complete through `kpp_request_complete()`.

## Dependencies
The header depends on public KPP APIs and `crypto/algapi.h`.

## Integration Points
ECDH and DH implementations use this layer to expose key agreement to the crypto API. Template users can wrap KPP algorithms while preserving public-key generation, shared-secret computation, and max-size contracts.

## Risks
Secret encoding, output buffer sizing, and request context alignment are frequent failure points. Spawn lifetime and instance private data must match crypto template expectations.

## Test and Build Signals
Signals include KPP known-answer tests, ECDH/DH key exchange success, invalid secret rejection, max-size checks, and clean module unload after registration.
