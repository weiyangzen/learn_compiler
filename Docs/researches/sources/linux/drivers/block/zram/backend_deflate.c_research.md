# Research: sources/linux/drivers/block/zram/backend_deflate.c

## Purpose
This file adapts zlib deflate/inflate into zram's `zcomp_ops` backend model, including support for per-compressor level and window-bit parameters.

## Important APIs/Data Structures
- `struct deflate_ctx`: holds separate `z_stream_s` instances for compression and decompression plus their workspaces.
- Parameter defaults: `DEFLATE_DEF_WINBITS` and `DEFLATE_DEF_MEMLEVEL`.
- `deflate_setup_params()` fills unset `level` and `deflate.winbits` fields in `struct zcomp_params`.
- `backend_deflate`: exported backend named `"deflate"`.

## Control Flow
- `deflate_create()` allocates `deflate_ctx`, allocates zlib workspaces with `vzalloc`, and initializes both compressor and decompressor streams.
- `deflate_compress()` resets the compressor stream, points it at the request buffers, runs `zlib_deflate(..., Z_FINISH)`, and stores `total_out` back into `req->dst_len`.
- `deflate_decompress()` resets the inflater, wires request buffers, and expects `zlib_inflate(..., Z_SYNC_FLUSH)` to finish exactly at `Z_STREAM_END`.
- `deflate_destroy()` tears both streams down, calls `zlib_*End()`, frees workspaces, and frees the wrapper context.

## Dependencies
- zlib kernel API from `<linux/zlib.h>`.
- Shared parameter and context structures from `zcomp.h`.

## Integration Points
- Selected into `zcomp.c` through `backend_deflate.h` and `CONFIG_ZRAM_BACKEND_DEFLATE`.
- Uses the `struct deflate_params` union member defined in `zcomp.h`, so parameter shape is shared with the generic compressor layer.

## Risks
- Stream initialization has multiple allocation and setup failure points; cleanup correctness is important.
- The backend treats non-`Z_STREAM_END` results as invalid, so truncated or oversized data converts directly to `-EINVAL`.
- Parameter defaults are embedded here, so changing them changes runtime behavior without touching the generic dispatcher.

## Test/Build Signals
- Build signals are successful linkage against the kernel zlib APIs and matching `struct deflate_params` definitions.
- Runtime signals include accepted default parameter initialization, successful context creation, and round-trip compression/decompression without `-EINVAL`.
