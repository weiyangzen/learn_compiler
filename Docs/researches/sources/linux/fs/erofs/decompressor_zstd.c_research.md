# Research: sources/linux/fs/erofs/decompressor_zstd.c

## Purpose
This file implements EROFS Zstandard decompression support using a reusable pool of zstd streaming workspaces.

## Important APIs/Data Structures
The exported decompressor object is `z_erofs_zstd_decomp`. Internal state is `struct z_erofs_zstd`, which carries a list link, bounce page, workspace pointer, and workspace size. Global state tracks maximum dictionary size, stream counts, list head, spinlock, and waitqueue.

## Control Flow
Init allocates stream records, defaulting count to possible CPUs. `z_erofs_isolate_strms` removes either one or all available streams from the global list, waiting if needed. Config loading validates format and window log, computes dictionary and workspace sizes, isolates all streams, replaces workspaces when growth is required, restores the pool, updates availability, and wakes waiters. Decompression fixes input size, obtains one stream, initializes a zstd dstream with the max dictionary size and workspace, uses `z_erofs_stream_switch_bufs` to advance buffers, calls `zstd_decompress_stream`, and returns errors or completion status before returning the stream to the pool.

## Dependencies
The file depends on `linux/zstd.h`, EROFS stream helpers, kvmalloc/kvfree for workspaces, module parameters, spinlocks, waitqueues, and ZSTD on-disk config definitions.

## Integration Points
`decompressor.c` registers the ZSTD decompressor when `CONFIG_EROFS_FS_ZIP_ZSTD` is enabled. Superblock config parsing invokes its config hook based on available algorithm bits.

## Risks
Workspace resizing temporarily drains the pool and can block on active streams. Failure during workspace allocation must restore streams and preserve a usable max dict size. Streaming error detection must distinguish zstd errors from unexpected end-of-stream conditions.

## Test/Build Signals
Tests should cover valid window logs, unsupported formats, workspace resize, concurrent ZSTD decompression, malformed streams, output-gap filling, and exit after all streams return.
