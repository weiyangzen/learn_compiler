# Research: sources/linux/include/crypto/internal/akcipher.h

## Purpose
This internal header supports asymmetric cipher algorithm providers and templates, including instance wrapping, spawn handling, request context access, and algorithm registration.

## Important APIs and Data Structures
`struct akcipher_instance` embeds a crypto instance plus `struct akcipher_alg`. `struct crypto_akcipher_spawn` stores child-spawn state. Inline helpers return request and transform contexts, DMA-aligned storage, instance contexts, algorithm names, spawned algorithms, and child transforms.

## Control Flow
Providers register `struct akcipher_alg` objects with `crypto_register_akcipher()`. Templates grab child algorithms, spawn transforms, set request-size requirements, register instances, and drop spawns on teardown. Completion is routed through `akcipher_request_complete()`.

## Dependencies
The header depends on public akcipher APIs and `crypto/algapi.h` for instances, spawns, and template registration.

## Integration Points
RSA and padding templates use this surface to wrap base public-key operations. Asymmetric key and signature verification code reaches these algorithms through the public crypto allocation APIs.

## Risks
Key material sizes and request context sizes vary by algorithm, so wrappers must allocate enough space and maintain alignment. Spawned algorithms must be dropped exactly once. Completion paths must handle synchronous errors and asynchronous callbacks uniformly.

## Test and Build Signals
Signals include successful builds of RSA/padding templates, akcipher registration self-tests, key parse/setkey paths, and encrypt/decrypt/signature-like operations returning expected errors for malformed keys or short buffers.
