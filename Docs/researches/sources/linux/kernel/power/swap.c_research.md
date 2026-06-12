# Research: sources/linux/kernel/power/swap.c

## Purpose
`swap.c` stores and reloads hibernation images on a swap device. It manages swap-map metadata, swap-page allocation tracking, synchronous and asynchronous block I/O, optional compression/decompression, CRC verification, image signatures, and the sysfs/boot controls for hibernation compression thread count.

## Important APIs/Data Structures
- `struct swsusp_header` overlays the swap header page with hibernation signature, original swap signature, image map sector, flags, hardware signature, and CRC.
- `struct swap_map_page`, `struct swap_map_page_list`, and `struct swap_map_handle` implement a file-like list of swap sectors for image pages.
- `struct swsusp_extent` tracks allocated swap offsets in an rbtree so failed saves can free them.
- `struct hib_bio_batch` tracks async BIO batches and errors.
- Compression structures `struct cmp_data`, `struct dec_data`, and `struct crc_data` drive worker threads for crypto acomp and CRC32.
- Public APIs include `alloc_swapdev_block()`, `free_all_swap_pages()`, `swsusp_swap_in_use()`, `swsusp_write()`, `swsusp_read()`, `swsusp_check()`, `swsusp_close()`, and `swsusp_unmark()`.

## Control Flow
Saving starts with `swsusp_write()`. It opens or finds the resume swap device with `get_swap_writer()`, writes the `swsusp_info` header page from `snapshot_read_next()`, then writes the remaining stream either uncompressed through `save_image()` or compressed through `save_compressed_image()`. Each page is assigned a swap slot, written, and recorded in swap-map pages. On success, `mark_swapfiles()` replaces the swap signature with `S1SUSPEND`, records the first map sector and flags, and optionally stores CRC and hardware signature.

The compressed save path reads chunks from the snapshot stream into per-thread buffers, compresses with the configured acomp algorithm, writes a `size_t` compressed-length header plus compressed data pages, and computes CRC over uncompressed data in a separate thread.

Resume starts with `swsusp_check()`, which opens the resume block device, reads the header, verifies `S1SUSPEND`, restores the original swap signature immediately, stores header flags, and checks hardware signature if present. `swsusp_read()` then reads the first image header, loads swap-map pages, and calls either `load_image()` or `load_compressed_image()`. The uncompressed loader writes pages directly through `snapshot_write_next()`. The compressed loader reads ahead into a ring buffer, dispatches decompression workers, copies uncompressed pages into snapshot buffers, finalizes the image, and verifies CRC when requested.

## Dependencies
- Snapshot streaming from `snapshot.c`.
- Swap allocation and swap-device translation from the swap subsystem.
- Block-device file opening, BIO submission, blk plug batching, and virtual page I/O.
- Crypto acomp API for LZO/LZ4 compression and decompression.
- CRC32, kthreads, vmalloc, atomic variables, waitqueues, and CPU-count helpers.
- Hibernation flags and compressor name from `power.h` and `hibernate.c`.

## Integration Points
- `hibernate.c` calls `swsusp_write()`, `swsusp_check()`, `swsusp_read()`, `swsusp_close()`, and `swsusp_unmark()`.
- `/dev/snapshot` uses `alloc_swapdev_block()`, `free_all_swap_pages()`, and `swsusp_swap_in_use()` for userspace image management.
- `/sys/power/hibernate_compression_threads` and `hibernate_compression_threads=` tune compression/decompression worker limits.
- The resume kernel reads `swsusp_header_flags` before full image load to choose compression support.

## Risks
- The swap header is temporarily modified; failures must restore signatures or the swap device can become unusable.
- Swap-map and extent tracking must stay consistent to avoid leaked or double-freed swap slots.
- Compressed streams depend on length headers, page alignment, CRC, and matching compressor selection between save and restore.
- Async BIO writes copy source pages to temporary pages; memory pressure can force synchronous fallback or fail.
- `swsusp_check()` restores the swap signature before full restore, so subsequent failure paths must handle partially consumed images correctly.

## Test/Build Signals
- Build coverage should include `CONFIG_HIBERNATION`, `CONFIG_SUSPEND` for `swsusp_unmark()`, and enabled crypto algorithms.
- Runtime save logs show image progress, write speed, compression thread count, compressed size, and `Image saving done`.
- Runtime resume logs show signature detection, load/decompression progress, read speed, and CRC mismatch errors if corrupted.
- Tests should cover compressed and `SF_NOCOMPRESS_MODE`, insufficient swap, bad hardware signature, corrupted compressed length, and sysfs thread-count parsing.
