# Research: sources/linux/include/crypto/internal/hash.h

## Purpose
This header provides internal hash framework helpers for ahash and shash algorithms, including registration, template instances, spawns, request walking, fallback requests, and state import/export core operations.

## Important APIs and Data Structures
`struct crypto_hash_walk` tracks scatterlist walking for ahash input. `struct ahash_instance` and `struct shash_instance` wrap template instances. `struct crypto_ahash_spawn` and `struct crypto_shash_spawn` represent child algorithms. Flags such as `CRYPTO_AHASH_ALG_BLOCK_ONLY`, `FINAL_NONZERO`, `FINUP_MAX`, and `NO_EXPORT_CORE` describe implementation constraints.

## Control Flow
Providers register ahash or shash algorithms, templates grab child hashes and register instances, and request paths use hash walking helpers to process scatterlists. Shash-to-ahash bridge helpers implement update, finup, and digest on top of shash descriptors. Export/import core helpers preserve partial state around buffered block data.

## Dependencies
The header depends on `crypto/algapi.h`, public hash APIs, scatterlists, crypto queues, and transform context layout rules.

## Integration Points
Digest, MAC, KDF, and signature code use hash transforms exposed by this framework. Templates such as HMAC and wrappers use spawn helpers and fallback request macros.

## Risks
Hash state size and request size must be exact, especially for export/import and fallback-on-stack helpers. Algorithms flagged block-only or final-nonzero need callers and templates to preserve finalization semantics. Scatterlist walking errors can drop bytes or overrun buffers.

## Test and Build Signals
Signals include hash crypto self-tests, HMAC/template builds, ahash scatterlist tests, export/import round trips, fallback paths, and shash/ahash bridge equivalence.
