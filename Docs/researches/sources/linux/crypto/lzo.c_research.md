# Research: sources/linux/crypto/lzo.c

## Purpose
Registers the plain LZO1X codec as a synchronous compression transform named `lzo`. It is the non-RLE sibling of `lzo-rle.c` and provides a thin Crypto API adapter around the kernel LZO compression library.

## Important APIs/data structures
The key pieces are `lzo_alloc_ctx()`, `lzo_free_ctx()`, `__lzo_compress()`, `__lzo_decompress()`, and the exported `struct scomp_alg scomp`. Like the RLE variant, it allocates a reusable compression workspace and converts between the library's `size_t` lengths and the Crypto API's `unsigned int` interface.

## Control flow
Compression requests call `lzo1x_1_compress_safe()` and store the resulting length if the library returns `LZO_E_OK`; otherwise the wrapper fails with `-EINVAL`. Decompression uses `lzo1x_decompress_safe()` and the same length-adaptation pattern. Module init registers the algorithm and module exit unregisters it.

## Dependencies
Depends on `<linux/lzo.h>` and the internal synchronous compression type. The workspace is allocated with `kvmalloc()` so the algorithm can tolerate larger contexts without demanding physically contiguous memory.

## Integration points
It is consumed through the standard `scomp` infrastructure and can therefore be reached directly by synchronous compression users or indirectly by the async bridge. It also shares operational expectations with `lzo-rle.c`, making the pair easy to compare or swap at the algorithm-selection layer.

## Risks
The wrapper exposes raw LZO behavior without adding framing, checksums, or richer error translation. Incorrect destination sizing still causes failures, and the unsigned-int to size_t length conversion is another place where callers must stay within the codec's practical bounds. Because decompression uses the generic safe decoder, format confusion between `lzo` and `lzo-rle` remains a consumer-side concern.

## Test/build signals
The build signal is successful registration against both the LZO library and the `scomp` core. Runtime validation is straightforward round-trip compression with correct output-length updates and clean `-EINVAL` failure reporting on malformed or undersized inputs.
