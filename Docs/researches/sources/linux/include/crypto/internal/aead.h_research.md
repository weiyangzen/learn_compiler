# Research: sources/linux/include/crypto/internal/aead.h

## Purpose
This header provides internal AEAD glue for algorithm instances, spawns, queues, context access, request completion, registration, and request-size management.

## Important APIs and Data Structures
`struct aead_instance` wraps `struct crypto_instance` with an AEAD algorithm definition. `struct crypto_aead_spawn` describes a template child spawn. `struct aead_queue` embeds `struct crypto_queue` for queued AEAD requests. Inline helpers expose transform context, DMA-aligned context, request context, instance context, and spawned algorithm pointers.

## Control Flow
Templates call `crypto_grab_aead()` to bind a child algorithm, use spawn helpers to allocate transforms, set request sizes with `crypto_aead_set_reqsize()` or DMA-aware variants, and register instances with `aead_register_instance()`. Request completion funnels through `aead_request_complete()`, preserving the async request callback contract.

## Dependencies
The header depends on public AEAD APIs, crypto algorithm template APIs, generic queues, and standard Linux type definitions.

## Integration Points
AEAD templates such as modes, wrappers, and generated-IV algorithms use these helpers to compose child algorithms. AEAD drivers use registration helpers to publish algorithms to the crypto API.

## Risks
Incorrect request-size or DMA alignment setup corrupts per-request private data. Spawn lifetime must be paired with `crypto_drop_aead()`. Template code must preserve chunksize and authsize semantics when wrapping child algorithms.

## Test and Build Signals
Build coverage comes from AEAD providers and templates. Runtime signals include template allocation and teardown, successful async completion callbacks, crypto self-tests for registered AEADs, and correct operation with DMA-aligned contexts.
