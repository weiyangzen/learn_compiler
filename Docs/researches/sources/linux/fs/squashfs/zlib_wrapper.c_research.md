# Research: sources/linux/fs/squashfs/zlib_wrapper.c

## Purpose
Implements the SquashFS zlib decompressor wrapper using the kernel zlib inflate API.

## Important APIs/Data Structures
- Uses `z_stream` with a vmalloc workspace.
- `zlib_init()`, `zlib_free()`, and `zlib_uncompress()` implement algorithm callbacks.
- `squashfs_zlib_comp_ops` advertises zlib support with `alloc_buffer = 1`.

## Control Flow
Init allocates a zlib stream and workspace. Decompression initializes output to the first actor page, feeds BIO segments as input, initializes inflate on first use, advances output pages as they fill, and stops only on `Z_STREAM_END`. It finalizes with `zlib_inflateEnd()` and returns `total_out`.

## Dependencies
Depends on kernel zlib, vmalloc, BIO iteration, and page actor callbacks. Usually enabled by default through Kconfig.

## Integration Points
Selected by compression ID `ZLIB_COMPRESSION`, often the baseline SquashFS compressor. Decompressor thread models serialize or replicate `z_stream` instances as configured.

## Risks
Inflate initialization/finalization failures or premature input exhaustion return `-EIO`. Because zlib has mutable stream state, each concurrent decompressor must use its own stream or be serialized by thread ops.

## Test/Build Signals
Mount/read zlib SquashFS images in all thread modes. Corrupt zlib streams should fail reads cleanly and not leave zlib state unusable for later reads.
