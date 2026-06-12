# Research: sources/linux/drivers/crypto/aspeed/aspeed-hace.h

## Purpose
Defines the register map, command/status bitfields, DMA sizing constants, engine/request context structures, and cross-file function prototypes for the Aspeed HACE hash and symmetric crypto drivers.

## Important APIs/Data Structures
- Register offsets such as `ASPEED_HACE_SRC`, `ASPEED_HACE_CMD`, `ASPEED_HACE_HASH_SRC`, and `ASPEED_HACE_HASH_CMD`.
- Command/status bitfields for cipher and hash operation selection, interrupt enable, sg-control, CTR IV modes, and SHA-family selection.
- `struct aspeed_sg_list`: two-word descriptor format used by AST2600 scatter-gather execution.
- `struct aspeed_engine_hash` and `struct aspeed_engine_crypto`: shared in-flight state with tasklets, busy flags, DMA buffers, request pointers, and resume callbacks.
- `struct aspeed_sham_ctx`, `struct aspeed_sham_reqctx`: hash transform and request state including digest image, counters, sg walk metadata, and DMA-aligned scratch buffer.
- `struct aspeed_cipher_ctx`, `struct aspeed_cipher_reqctx`: symmetric-key context with key material, fallback transform, and request-specific command/sg counts.
- `struct aspeed_hace_dev`: top-level device record with both crypto-engine instances.
- Registration prototypes `aspeed_register_hace_hash_algs()` / `aspeed_register_hace_crypto_algs()` and matching unregister functions.

## Control Flow
This header contains no runtime logic itself. Instead, its macros and structs define the state machines implemented across `aspeed-hace.c`, `aspeed-hace-crypto.c`, and `aspeed-hace-hash.c`. Callers populate request contexts using these shared layouts, set command bits with the provided macros, and use `ast_hace_read()` / `ast_hace_write()` to interact with the device.

## Dependencies
- Kernel crypto headers for AES, hash, engine, and SHA constants.
- Linux bit, type, compiler-attribute, and interrupt definitions.
- Cross-module inclusion by all Aspeed HACE implementation units in this subset.

## Integration Points
- Acts as the ABI between the HACE core platform driver and the hash/symmetric algorithm modules.
- Encodes hardware-generation assumptions such as AST2500 vs AST2600 version values and buffer sizing used during probe.
- Exported prototypes let the platform driver register only the algorithms enabled by Kconfig while keeping implementations split by function.

## Risks
- Header-level macro or struct changes ripple across multiple translation units and can silently break DMA layout, context offsets, or command composition.
- Several command bits are overloaded by hardware generation and mode; using the wrong combination in a caller can produce hard-to-debug device behavior.
- Buffer lengths and alignment assumptions are centralized here, so stale constants would undermine both probe-time allocation and request-time bounds checks.

## Test/Build Signals
- Primary signals are compile-time: consistent structure layout usage, valid macro references, and successful cross-file linkage.
- Runtime signals are indirect through the HACE implementation files; mismatches usually surface as wrong register programming, failed DMA mapping, or corrupted cipher/hash output.
