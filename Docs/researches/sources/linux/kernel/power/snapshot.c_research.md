# Research: sources/linux/kernel/power/snapshot.c

## Purpose
`snapshot.c` is the memory-image engine for software suspend. It builds bitmaps over physical memory, preallocates storage for copied pages, creates the hibernation image stream, reloads an image stream into safe memory, and prepares page backup lists for the architecture-level atomic restore.

## Important APIs/Data Structures
- `struct memory_bitmap`, `struct mem_zone_bm_rtree`, `struct rtree_node`, and `struct bm_position` represent PFN bitmaps as per-zone radix trees with fast linear iteration.
- `struct linked_page` and `struct chain_allocator` allocate metadata from page chains.
- `forbidden_pages_map` tracks pages that must not be saved or reused; `free_pages_map` tracks free or allocated image pages.
- `orig_bm`, `copy_bm`, and `zero_bm` track original saveable PFNs, allocated copy PFNs, and pages whose contents are all zero.
- `restore_pblist` holds normal-memory page backup entries for unsafe restore destinations; highmem builds add `highmem_pblist`.
- Public functions include `create_basic_memory_bitmaps()`, `free_basic_memory_bitmaps()`, `hibernate_preallocate_memory()`, `swsusp_save()`, `swsusp_free()`, `snapshot_get_image_size()`, `snapshot_read_next()`, `snapshot_write_next()`, `snapshot_write_finalize()`, `snapshot_image_loaded()`, `restore_highmem()`, and `register_nosave_region()`.

## Control Flow
Before hibernation, callers create basic memory bitmaps and `hibernate_preallocate_memory()` allocates image pages while shrinking memory toward `image_size`. It counts saveable normal and highmem pages, estimates metadata, reserves I/O and driver pages, preallocates copy pages, and frees excess pages.

During the architecture suspend callback, `swsusp_save()` drains per-CPU pages, counts saveable pages, verifies enough free memory remains, allocates any missing copy storage, and copies saveable pages into the allocated image pages. Zero-filled pages are recorded in `zero_bm` and omitted from the data stream. Metadata page counts are computed after copying.

Writers consume the image with `snapshot_read_next()`. The first page is `struct swsusp_info`, metadata pages pack original PFNs with a high-bit zero-page marker, and data pages return copy page addresses or a temporary buffer for highmem.

Readers load an image with `snapshot_write_next()`. The first page is checked against kernel identity and memory size, metadata unpacks original PFNs, `prepare_image()` marks unsafe pages and allocates safe pages/PBE lists, and subsequent calls return buffers for data. Zero pages are synthesized with `memset()`. `snapshot_write_finalize()` handles trailing highmem copies and recycles metadata once the image is complete.

## Dependencies
- Memory management primitives: zones, PFNs, page flags, free lists, highmem kmap, page poisoning/init-on-free, shrinkers, memblock nosave regions, and total reserve accounting.
- Architecture and MMU helpers for direct-map remapping, TLB flushing, and optional restore-image write protection.
- Hibernation structures and constants from `power.h`.
- Architecture swsusp code consumes `restore_pblist` and calls `swsusp_save()`.

## Integration Points
- `hibernate.c` uses preallocation, free, and highmem restore helpers around snapshot and restore transitions.
- `swap.c` and `user.c` use `snapshot_handle` streaming APIs to write/read images to swap or userspace.
- Architecture setup calls `register_nosave_region()` for memory that must be excluded.
- `power.h` exposes `image_size`, `reserved_size`, and snapshot APIs to sysfs and other kernel power files.

## Risks
- Bitmap correctness is critical: saving forbidden/free/offline/reserved/nosave pages or restoring into unsafe pages can corrupt the running kernel.
- The restore path must allocate only safe pages once original PFNs are known, because unsafe pages will be overwritten by the target image.
- Highmem handling has extra buffering and PBE lists; finalization must copy the last buffered highmem page.
- `snapshot_write_next()` uses static allocator state and assumes a single serialized hibernation image load.
- Optional restore-image protection changes page permissions and must be undone in `swsusp_free()`.

## Test/Build Signals
- Build coverage should include highmem and non-highmem, strict kernel RWX/direct-map support, and architecture hibernation headers.
- Hibernation save logs include image preallocation counts and `Image created` messages with copied and zero-page counts.
- Restore tests validate `snapshot_image_loaded()` after `snapshot_write_finalize()` and should exercise zero-page elision.
- Stress tests should vary `image_size`, memory pressure, highmem presence, page poisoning/init-on-free, and nosave regions.
