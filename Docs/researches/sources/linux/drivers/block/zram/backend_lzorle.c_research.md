# Research: sources/linux/drivers/block/zram/backend_lzorle.c

## Purpose
This file implements the LZO-RLE backend, which uses run-length-enhanced LZO compression while still decoding through the standard safe LZO decompressor interface.

## Important APIs/Data Structures
- `lzorle_create()` allocates `LZO1X_MEM_COMPRESS` bytes for compression scratch state.
- `lzorle_compress()` wraps `lzorle1x_1_compress()`.
- `lzorle_decompress()` wraps `lzo1x_decompress_safe()`.
- `backend_lzorle`: backend named `"lzo-rle"`.

## Control Flow
- Shared parameter hooks are empty because this implementation does not preprocess levels or dictionaries.
- Stream setup allocates scratch memory once per `zcomp_ctx`.
- Compression and decompression translate `LZO_E_OK` to success and otherwise return the library error code.
- Teardown frees the per-stream scratch allocation.

## Dependencies
- Kernel LZO APIs, including the RLE compressor entry point from `<linux/lzo.h>`.
- Generic zram backend abstractions from `zcomp.h`.

## Integration Points
- Registered alongside plain LZO in `zcomp.c` under the same `CONFIG_ZRAM_BACKEND_LZO` gate.
- Serves as the default backend in `Kconfig` unless another default compressor is selected.

## Risks
- Like plain LZO, this file does not normalize non-success library codes beyond passing them back to the caller.
- The runtime distinction from plain LZO is only the compressor entry point and exposed name, so config/build drift could easily hide one variant.

## Test/Build Signals
- Build signals are successful linkage against the LZO-RLE compressor symbol.
- Runtime signals are that `"lzo-rle"` appears in the available compressor list and can compress/decompress pages without backend setup failures.
