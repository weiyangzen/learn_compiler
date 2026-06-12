# Research: sources/linux/lib/crypto/sha1.c

## Purpose
This file implements generic SHA-1 and HMAC-SHA1 library functions, with optional architecture-specific block compression.

## Important APIs/Data Structures
Public exports include `sha1_init()`, `sha1_update()`, `sha1_final()`, `sha1()`, `hmac_sha1_preparekey()`, `hmac_sha1_init()`, `hmac_sha1_init_usingrawkey()`, `hmac_sha1_final()`, `hmac_sha1()`, and `hmac_sha1_usingrawkey()`. Core state is `struct sha1_ctx`, `struct sha1_block_state`, `struct hmac_sha1_key`, and `struct hmac_sha1_ctx`.

## Control Flow
The generic compressor expands a 16-word rolling workspace into 80 SHA-1 rounds. Update buffers partial blocks, compresses full blocks via `sha1_blocks`, and leaves remainders in `ctx->buf`. Finalization appends SHA-1 padding and bit length, emits big-endian state words, then callers zeroize contexts. HMAC preparation derives inner and outer precomputed states by hashing padded key blocks.

## Dependencies
It uses crypto HMAC constants, SHA-1 constants, unaligned big-endian helpers, word operations, exports, module hooks, and `fips.h`. With `CONFIG_CRYPTO_LIB_SHA1_ARCH`, it includes `sha1.h` from the architecture directory.

## Integration Points
Architecture hooks replace only `sha1_blocks`; the streaming and HMAC APIs remain shared. FIPS module initialization optionally performs an HMAC-SHA1 self-test.

## Risks
Bytecount overflow is not explicitly widened beyond 64-bit SHA-1 length semantics. HMAC finalization hand-builds the outer padded block and depends on exact digest and block sizes. Workspace and context zeroization protect transient key material.

## Test/Build Signals
KUnit SHA-1/HMAC tests and FIPS self-test failures are primary signals. Architecture builds validate the `$(SRCARCH)/sha1.h` include contract.
