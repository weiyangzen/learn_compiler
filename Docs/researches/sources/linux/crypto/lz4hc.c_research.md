# Research: sources/linux/crypto/lz4hc.c

## Purpose
Registers the high-compression LZ4HC codec as an `scomp` algorithm named `lz4hc`. It mirrors the plain LZ4 wrapper but selects the high-compression workspace and compression entry point while reusing standard LZ4-safe decompression.

## Important APIs/data structures
`lz4hc_alloc_ctx()` and `lz4hc_free_ctx()` manage the larger `LZ4HC_MEM_COMPRESS` workspace. `__lz4hc_compress_crypto()` calls `LZ4_compress_HC()` with `LZ4HC_DEFAULT_CLEVEL`, `__lz4hc_decompress_crypto()` uses `LZ4_decompress_safe()`, and the `scomp` descriptor advertises the transform to the Crypto API.

## Control flow
On init the module registers one synchronous compression algorithm. Compression allocates or reuses caller context, invokes the HC encoder, rejects a zero-byte result, and records the actual compressed length. Decompression is symmetric with the plain LZ4 wrapper: safe decode, length update, and `-EINVAL` on library failure. Unregistration happens at module exit.

## Dependencies
Depends on the same `scompress` infrastructure as `lz4.c` plus the LZ4 kernel library. It chooses `vmalloc()` for workspace allocation because the HC workspace is substantial and not performance-critical enough to justify fragile physically contiguous allocations.

## Integration points
Consumers see this as the `lz4hc` crypto compression algorithm and can access it through the generic `scomp` and async-compression layers. Functionally it sits beside `lz4`, trading more CPU and workspace for better compression density while sharing the same downstream decompression behavior.

## Risks
The wrapper inherits raw LZ4HC stream semantics, so callers must manage framing and output sizing externally. A codec-level failure is collapsed to `-EINVAL`, which is simple but not very diagnostic. The default compression level is hard-coded, so future tuning would require source changes rather than policy configuration.

## Test/build signals
Build-time success requires the LZ4HC symbols and `scomp` hooks to resolve. Runtime confidence comes from generating valid compressed output, successfully round-tripping through decompression, and observing that HC-specific compression works with the same destination sizing discipline as plain LZ4.
