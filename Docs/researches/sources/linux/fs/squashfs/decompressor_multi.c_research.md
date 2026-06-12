# Research: sources/linux/fs/squashfs/decompressor_multi.c

## Purpose
Implements the dynamic multi-stream decompressor thread model. It allows concurrent SquashFS decompression by allocating up to `msblk->max_thread_num` algorithm streams and sharing them through a protected free list.

## Important APIs/Data Structures
- `struct squashfs_stream` stores shared compressor options, a stream free list, mutex, available-stream count, and wait queue.
- `struct decomp_stream` wraps one algorithm-specific stream.
- `squashfs_decompressor_multi` exports the `squashfs_decompressor_thread_ops` implementation.
- `MAX_DECOMPRESSOR` defaults to twice the number of online CPUs.

## Control Flow
Create allocates the shared state and one initial stream. Each decompression gets a stream from the list, allocates a new one if under the configured limit, or waits for a stream to return. After the algorithm decompresses, the stream is returned and waiters are woken. Destroy frees all streams and shared compressor options.

## Dependencies
Depends on mutexes, wait queues, CPU count, list APIs, and the algorithm-level `msblk->decompressor` callbacks. `super.c` selects this implementation via Kconfig defaults or `threads=` mount options.

## Integration Points
`block.c` calls this through `msblk->thread_ops->decompress()`. `super.c` uses `.max_decompressors()` to validate numeric thread mount options and initialize `max_thread_num`.

## Risks
Memory pressure during dynamic stream allocation falls back to waiting, so deadlocks would occur if streams were not reliably returned. Shared `comp_opts` must remain valid for all streams until destroy. Online CPU changes are not dynamically reflected beyond the max calculation at query time.

## Test/Build Signals
Parallel file reads on compressed SquashFS images should show concurrent decompression without corruption. Mounting with numeric `threads=` must reject values above `.max_decompressors()`.
