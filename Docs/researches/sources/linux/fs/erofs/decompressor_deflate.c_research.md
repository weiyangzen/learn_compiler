# Research: sources/linux/fs/erofs/decompressor_deflate.c

## Purpose
This file implements EROFS DEFLATE decompression support using in-kernel zlib, with optional crypto acceleration for full non-partial requests.

## Important APIs/Data Structures
The exported decompressor object is `z_erofs_deflate_decomp`. Internal state is `struct z_erofs_deflate`, which contains a linked-list node, zlib stream, and bounce page. Global stream pool variables, a spinlock, and a waitqueue manage reusable zlib contexts.

## Control Flow
Init defaults the stream count to the number of possible CPUs. Config loading validates DEFLATE config, rejects unsupported window bits, and lazily allocates zlib stream workspaces under a mutex. Decompression first tries `z_erofs_crypto_decompress` for full requests when acceleration is enabled. Software decompression fixes input size, waits for an available stream, initializes raw DEFLATE inflate, uses `z_erofs_stream_switch_bufs` to advance pages and handle overlaps, calls `zlib_inflate` until output is complete or a stream end condition is met, ends the zlib stream, returns the context to the pool, and wakes waiters.

## Dependencies
The file depends on `linux/zlib.h`, EROFS stream switching helpers, optional crypto acceleration, module parameter support, spinlocks, waitqueues, and vmalloc for zlib workspaces.

## Integration Points
`decompressor.c` registers this object in `z_erofs_decomp[]` when `CONFIG_EROFS_FS_ZIP_DEFLATE` is enabled. Superblock compression config parsing calls its config hook before compressed files can be read.

## Risks
The global stream pool can block decompressors when all contexts are busy. The comment notes in-kernel zlib cannot customize windowbits, so config validation is limited. Error paths must always return streams to the pool and unmap local mappings.

## Test/Build Signals
Tests should cover stream pool allocation, concurrent DEFLATE reads beyond stream count, malformed streams, partial decoding, crypto fallback, invalid config sizes/windowbits, and module parameter stream sizing.
