# Research: sources/linux/include/crypto/internal/skcipher.h

## Purpose
This header supplies internal skcipher and lskcipher framework helpers: template instances, spawns, scatterlist walking, registration, request context access, and simple block-cipher wrapper allocation.

## Important APIs and Data Structures
`struct skcipher_instance` and `struct lskcipher_instance` wrap crypto instances. `struct crypto_skcipher_spawn` and `struct crypto_lskcipher_spawn` describe child algorithms. `struct skcipher_walk` tracks SG traversal, mapped pages, IV, block/chunk sizes, flags, and total bytes. `struct skcipher_ctx_simple` stores a child single-block cipher for simple mode wrappers.

## Control Flow
Providers register skcipher or lskcipher algorithms. Templates grab child algorithms, allocate instances, set request sizes, and use walk helpers to process virtual or AEAD-backed scatterlists. Simple instance helpers allocate wrappers around a child cipher and expose child algorithm accessors.

## Dependencies
The header depends on `crypto/algapi.h`, internal cipher helpers, public skcipher APIs, scatterlists, and Linux type definitions.

## Integration Points
Block cipher modes, AEAD constructions using skcipher walks, and linear cipher wrappers rely on this API. It bridges raw cipher algorithms to scatterlist-based symmetric cipher transforms.

## Risks
Scatterwalk state, IV updates, chunk sizes, and alignment are easy to mishandle and can corrupt data or break mode security. Request-size and DMA context sizing must include child requirements. AEAD walk variants must respect associated-data layout.

## Test and Build Signals
Signals include skcipher/lskcipher self-tests, mode wrapper tests, scatterlist boundary tests, request-size validation, and AEAD encryption/decryption paths that use skcipher walks.
