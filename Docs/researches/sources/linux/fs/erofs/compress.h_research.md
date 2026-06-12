# Research: sources/linux/fs/erofs/compress.h

## Purpose
This header defines the internal decompression interface for EROFS compressed data and shared stream-buffer helpers used by LZ4, LZMA, DEFLATE, ZSTD, and optional crypto acceleration.

## Important APIs/Data Structures
Key structures are `struct z_erofs_decompress_req`, `struct z_erofs_decompressor`, and `struct z_erofs_stream_dctx`. It declares the decompressor registry `z_erofs_decomp[]`, concrete algorithm implementations, short-lived page markers, stream buffer switching, input-size fixup, subsystem init/exit, and crypto engine controls.

## Control Flow
The header has no direct runtime flow but defines callback contracts: each decompressor may provide config, decompress, init, and exit hooks. Request objects describe input pages, output pages, offsets, sizes, algorithm id, inplace/partial/fillgap behavior, and allocation flags.

## Dependencies
It depends on EROFS internals, page-pool helpers, on-disk algorithm constants from `erofs_fs.h`, and optional `CONFIG_EROFS_FS_ZIP_ACCEL` for crypto engine operations.

## Integration Points
Compression mapping and zdata code outside this listed subset build `z_erofs_decompress_req` and dispatch through `z_erofs_decomp[]`. Algorithm files implement the declared decompressor objects, while `decompressor.c` provides common LZ4 and stream switching helpers.

## Risks
The request contract is sensitive to page ownership, inplace overlap, and partial decoding. Short-lived pages are identified through `page->private`, so misuse can leak pages or return non-owned pages to the pool. Crypto acceleration stubs must match non-accelerated builds.

## Test/Build Signals
Tests should compile all algorithm combinations, exercise partial and full decompression, NULL output gaps, inplace IO, and short-lived page recycling. Crypto sysfs or mount configuration should show enabled engines only when acceleration is built.
