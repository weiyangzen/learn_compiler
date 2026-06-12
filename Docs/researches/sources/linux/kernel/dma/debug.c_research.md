# Research: sources/linux/kernel/dma/debug.c

## Purpose
`debug.c` implements DMA API misuse detection. It tracks active DMA mappings in a hash table, reports mismatched map/unmap/sync calls, catches stack/vmalloc/text/rodata mappings, tracks cacheline overlaps, exposes state through debugfs, supports per-driver filtering, and detects leaked mappings when devices unbind.

## Important APIs and Data Structures
- `struct dma_debug_entry` records device, DMA address, size, type, direction, scatterlist counts, physical address, map-error-check state, cache cleanliness, and optional stack trace.
- `dma_entry_hash[HASH_SIZE]` stores active mappings by DMA address with per-bucket spinlocks.
- `free_entries` is a preallocated and dynamically grown pool of debug entries.
- `dma_active_cacheline` radix tree tracks active cachelines for overlap detection.
- Public hooks include `debug_dma_map_phys()`, `debug_dma_unmap_phys()`, `debug_dma_map_sg()`, `debug_dma_unmap_sg()`, coherent/noncoherent alloc/free hooks, sync hooks, `debug_dma_mapping_error()`, `debug_dma_map_single()`, and `debug_dma_dump_mappings()`.
- Debugfs files under `dma-api` expose disabled state, error counts, entry counts, driver filter, and dump output.

## Control Flow
`dma_debug_init()` initializes hash buckets, preallocates entries, sets `dma_debug_initialized`, and can be disabled by `dma_debug=off`. Mapping hooks allocate a debug entry, validate illegal memory sources where applicable, fill entry metadata, add it to the hash, and insert the initial cacheline into the radix tree. Unmap hooks construct a reference entry and call `check_unmap()`, which finds the original mapping, reports size/type/address/direction mismatches and missing `dma_mapping_error()` checks, removes the hash entry, and frees it.

Sync hooks find a containing mapping and validate size, direction, and SG counts. Debugfs initialization creates observability and tuning files. Bus notifiers report mappings still active when a driver unbinds. Command-line and debugfs driver filters restrict which errors are printed while still counting globally.

## Dependencies
The file depends on scatterlist APIs, DMA mapping helpers, SWIOTLB state, stack tracing, debugfs, radix tree, spinlocks, bus notifiers, device model, sections symbols for text/rodata ranges, and optional stacktrace support.

## Integration Points
`debug.h` declares the hooks used by generic DMA mapping code when `CONFIG_DMA_API_DEBUG` is enabled. Device buses call `dma_debug_add_bus()` to register leak notifiers. Debugfs consumers and kernel logs use this file for diagnosing DMA API violations.

## Risks
Debugging adds memory and runtime overhead and can globally disable itself on allocation failure. The hash matching logic handles duplicate DMA addresses with best-fit heuristics, but ambiguous duplicates can produce false positives or missed detections. Cacheline overlap checking intentionally exempts or mitigates some attributes and SWIOTLB cases; legitimate overlaps can still warn. Several debugfs-exposed counters are racy by design. The pool can grow dynamically, which may hide mapping leaks until memory pressure or log messages reveal growth.

## Test/Build Signals
Build coverage requires `CONFIG_DMA_API_DEBUG`; stack traces require `CONFIG_STACKTRACE`. Runtime signals include `/sys/kernel/debug/dma-api/*`, kernel warnings for double-free/unallocated unmap/direction mismatch/stack mapping/vmalloc mapping/cacheline overlap, `dma_debug_entries=` sizing, `dma_debug_driver=` filtering, and leak warnings on driver unbind.
