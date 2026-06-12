# Research: sources/linux/fs/squashfs/decompressor_single.c

## Purpose
Implements the single-stream decompressor model. All compressed block reads share one algorithm stream protected by a mutex.

## Important APIs/Data Structures
- `struct squashfs_stream` contains the algorithm stream pointer and a mutex.
- `squashfs_decompressor_single` exports the thread-ops table.
- `.max_decompressors()` returns `1`.

## Control Flow
Create allocates the wrapper stream, initializes the algorithm stream, frees compressor options, and initializes the mutex. Decompression locks the mutex, calls the algorithm `.decompress`, unlocks, and logs failures. Destroy frees the algorithm stream and wrapper.

## Dependencies
Depends on mutex, allocation, BIO declarations, and `msblk->decompressor` callbacks. Usually selected as the default Kconfig mode.

## Integration Points
`super.c` uses this as a default or when `threads=single` is parsed. `block.c` calls it for all compressed metadata and data blocks when selected.

## Risks
Single stream is simple but serializes all decompression, which can limit read parallelism. Correctness depends on the mutex covering algorithms with mutable stream state. Failed algorithm initialization propagates mount failure.

## Test/Build Signals
A build with `CONFIG_SQUASHFS_DECOMP_SINGLE` must link `squashfs_decompressor_single`. Runtime signal is correct mounting and reading under concurrent workloads without races, albeit serialized.
