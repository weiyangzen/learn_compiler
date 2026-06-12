# Research: sources/linux/drivers/block/zram/backend_lzo.c

## Purpose
This file provides the plain LZO backend for zram using the generic `zcomp_ops` interface.

## Important APIs/Data Structures
- `lzo_create()` allocates `LZO1X_MEM_COMPRESS` bytes of scratch memory in `zcomp_ctx.context`.
- `lzo_compress()` wraps `lzo1x_1_compress()`.
- `lzo_decompress()` wraps `lzo1x_decompress_safe()`.
- `backend_lzo`: backend named `"lzo"`.

## Control Flow
- Parameter setup and release are no-ops because this backend has no shared tunable preprocessing here.
- Stream creation allocates the compressor scratch area.
- Compression and decompression convert `LZO_E_OK` to success and otherwise return the library status code directly.
- `lzo_destroy()` frees the scratch area.

## Dependencies
- Kernel LZO API from `<linux/lzo.h>`.
- Shared zram backend types from `zcomp.h`.

## Integration Points
- Linked into zram when `CONFIG_ZRAM_BACKEND_LZO` is enabled and registered through `zcomp.c`.
- Shares the same config gate as the `lzo-rle` backend, giving zram two runtime names from one library family.

## Risks
- There is no parameter validation path, so all behavior comes directly from the library defaults.
- Returning raw LZO error codes means the generic layer may see library-specific negatives rather than normalized `-EINVAL`.

## Test/Build Signals
- Build signal is successful resolution of LZO compression/decompression symbols.
- Runtime signals are successful scratch allocation and correct round-trip compression when `"lzo"` is selected.
