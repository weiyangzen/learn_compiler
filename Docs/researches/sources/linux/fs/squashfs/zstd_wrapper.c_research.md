# Research: sources/linux/fs/squashfs/zstd_wrapper.c

## Purpose
Implements the SquashFS Zstandard decompressor wrapper using the kernel zstd streaming API.

## Important APIs/Data Structures
- `struct workspace` stores zstd workspace memory size and window size.
- `zstd_init()`, `zstd_free()`, and `zstd_uncompress()` implement callbacks.
- `squashfs_zstd_comp_ops` advertises ZSTD support with `alloc_buffer = 1`.

## Control Flow
Init computes the window size from block/metadata size, allocates a bounded zstd workspace, and stores it. Each decompression initializes a dstream in that workspace, feeds BIO segments into `zstd_in_buffer`, advances page actor output buffers as they fill, and stops when `zstd_decompress_stream()` returns zero.

## Dependencies
Depends on kernel zstd, vmalloc, BIO iteration, and page actors. Compiled under `CONFIG_SQUASHFS_ZSTD`.

## Integration Points
Selected by compression ID `ZSTD_COMPRESSION` through `decompressor.c`. Thread models must provide isolated workspaces per active stream.

## Risks
Workspace allocation failure prevents stream setup. zstd errors are logged with the zstd error code and returned as `-EIO`. Running out of output pages before stream completion is treated as corruption.

## Test/Build Signals
Build with ZSTD enabled and mount/read ZSTD images. Tests should include direct read mode, readahead, and corrupt stream handling.
