# Research: sources/linux/fs/erofs/decompressor_lzma.c

## Purpose
This file implements EROFS microLZMA decompression support using the kernel XZ decoder with a reusable stream pool.

## Important APIs/Data Structures
The exported decompressor object is `z_erofs_lzma_decomp`. Internal state is `struct z_erofs_lzma`, containing a linked-list node, `struct xz_dec_microlzma *state`, and a bounce page. Global state tracks maximum configured dictionary size, stream count, available stream count, list head, spinlock, and waitqueue.

## Control Flow
Init creates a default number of stream objects based on possible CPUs. Config loading validates config size, format, and dictionary bounds, then isolates all available streams under a resize mutex, reallocates decoder states for a larger dictionary size, restores the list, updates max dict size, and wakes waiters. Decompression fixes input size, waits for a stream, resets the microLZMA decoder for the request sizes, then loops through `z_erofs_stream_switch_bufs` and `xz_dec_microlzma_run` until output completes or an error occurs. The stream is returned to the pool afterward.

## Dependencies
The file depends on `linux/xz.h`, EROFS stream helpers, page-pool allocation, module parameters, spinlocks, waitqueues, and on-disk LZMA config limits from `erofs_fs.h`.

## Integration Points
`decompressor.c` registers this decompressor when `CONFIG_EROFS_FS_ZIP_LZMA` is enabled. Config parsing must run before images with LZMA-compressed clusters are readable.

## Risks
Dictionary resizing isolates the entire pool and can wait for active streams, so deadlock avoidance relies on the resize mutex and wakeups. Invalid dictionary sizes are rejected, but memory pressure during decoder allocation can partially fail and leave some streams without state if not handled carefully.

## Test/Build Signals
Tests should cover valid and invalid LZMA configs, dictionary resize upward, concurrent decompression during resize, malformed compressed data, partial decoding, and clean exit with all streams returned.
