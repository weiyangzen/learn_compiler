# Research: sources/linux/lib/zstd/compress/zstd_compress_superblock.h

## Purpose
`zstd_compress_superblock.h` declares the internal target-compressed-block-size API. It exists so the main compressor can route a parsed block through superblock splitting when `targetCBlockSize` is active.

## Important APIs/data structures
The single declared API is `ZSTD_compressSuperBlock(ZSTD_CCtx* zc, void* dst, size_t dstCapacity, void const* src, size_t srcSize, unsigned lastBlock)`. It takes the full compression context, destination buffer, original source span, and final-block flag. The header includes `<linux/zstd.h>` to make `ZSTD_CCtx` visible.

## Control flow
There is no executable flow in the header. The declared function represents a full block-to-many-block transform: input has already been parsed into the context sequence store, and the implementation emits one or more Zstd blocks.

## Dependencies
The only explicit dependency is the Linux Zstd public type header. The implementation depends heavily on private compression internals, but this header intentionally exposes only the context-level entry point.

## Integration points
The main compression pipeline calls `ZSTD_compressSuperBlock()` when it wants compressed blocks near `targetCBlockSize`. The function uses context-owned sequence stores, entropy states, parameters, workspace, and BMI2 capability, so the caller does not pass those pieces separately.

## Risks
Because the API accepts the whole context, it relies on the caller having already populated `zc->seqStore` and configured `zc->appliedParams` consistently with the source span. Passing a context in the wrong phase or with stale sequences would produce invalid output. The `lastBlock` flag is propagated into block headers and must match frame control flow.

## Test/build signals
Build coverage should verify the declaration is visible to the main compressor without leaking extra internals. Runtime signals are target-block-size compression tests that compare decompressed output, block framing, and final-block marking against expected behavior.
