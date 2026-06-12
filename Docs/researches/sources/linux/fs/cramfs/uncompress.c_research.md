# Research: sources/linux/fs/cramfs/uncompress.c

## Purpose
This file wraps zlib inflate for CramFS compressed block decompression. It owns the shared inflate stream and workspace used by all CramFS mounts.

## Important APIs/Data Structures
- Static `z_stream stream` is the single decompression stream.
- Static `initialized` reference-counts initialization calls.
- `cramfs_uncompress_block()` returns decompressed byte count or `-EIO`.
- `cramfs_uncompress_init()` and `cramfs_uncompress_exit()` allocate/free zlib workspace and initialize/end inflate state.

## Control Flow
Initialization allocates zlib workspace and initializes the inflate stream only on the first call. Each block decompression resets the stream, assigns input and output buffers, inflates with `Z_FINISH`, and returns `stream.total_out` on `Z_STREAM_END`. Reset failures try to end and reinitialize the stream. Exit decrements the initialization count and frees resources on the last user.

## Dependencies
It depends on Linux zlib inflate APIs, vmalloc/vfree for workspace allocation, and CramFS private declarations.

## Integration Points
`inode.c` calls init before filesystem registration, exit during module exit or failed registration, and `cramfs_uncompress_block()` from `cramfs_read_folio()` for compressed blocks.

## Risks
The decompressor is explicitly single-threaded because it uses one global `z_stream`; callers must serialize it with `read_mutex`. Inflate errors are logged and returned as `-EIO`, causing read failures. Initialization reference counting must remain balanced.

## Test/Build Signals
Build requires `ZLIB_INFLATE`. Runtime validation should read multiple compressed files, concurrent reads under serialization, corrupted compressed blocks producing `-EIO`, and module load/unload without workspace leaks.
