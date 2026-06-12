# Research: sources/linux/crypto/lzo-rle.c

## Purpose
Exposes the LZO-RLE codec as an `scomp` algorithm named `lzo-rle`. It adapts the LZO safe-compress and safe-decompress routines into the Crypto API compression contract and provides the required per-request workspace allocation.

## Important APIs/data structures
`lzorle_alloc_ctx()` allocates `LZO1X_MEM_COMPRESS` bytes with `kvmalloc()`, `lzorle_free_ctx()` releases them with `kvfree()`, `__lzorle_compress()` calls `lzorle1x_1_compress_safe()`, and `__lzorle_decompress()` delegates to `lzo1x_decompress_safe()`. The single `struct scomp_alg scomp` descriptor carries these callbacks.

## Control flow
Compression converts the caller's `unsigned int *dlen` into a temporary `size_t`, invokes the safe LZO-RLE encoder, checks for `LZO_E_OK`, then writes the final length back. Decompression follows the same pattern with the shared safe decoder. Module init and exit simply register and unregister the synchronous compression algorithm.

## Dependencies
Depends on `<linux/lzo.h>` for the codec implementation and on the internal synchronous compression framework. `kvmalloc()` is used instead of plain `kmalloc()` because the workspace can be large while still benefiting from fallback to vmalloc-backed allocation.

## Integration points
This file is one concrete codec provider for the generic `scomp` layer. Users that request `lzo-rle` through the Crypto API will route through these wrappers, and async callers can reach it indirectly through the bridge code in `crypto/scompress.c`.

## Risks
The wrapper trusts the library for all framing semantics and error classification, reducing every codec failure to `-EINVAL`. The conversion between `unsigned int` and `size_t` is documented but still a portability edge worth watching. Compression ratio and stream compatibility are specific to the LZO-RLE format and are not interchangeable with plain LZO despite the shared decompressor API shape.

## Test/build signals
Build success means the LZO-RLE entry points and `scomp` registration symbols are available. Runtime validation is a successful compress/decompress round trip with sane length updates and no stray `-EINVAL` returns for valid inputs.
