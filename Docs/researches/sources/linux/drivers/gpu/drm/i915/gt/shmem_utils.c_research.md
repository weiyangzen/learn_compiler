# Research: sources/linux/drivers/gpu/drm/i915/gt/shmem_utils.c

## Purpose
This file provides helper functions for creating, mapping, reading, and writing shmem-backed files used by i915 GT code, especially where firmware or captured state needs a file-like backing store.

## Important APIs/Data Structures
Public APIs are `shmem_create_from_data()`, `shmem_create_from_object()`, `shmem_pin_map()`, `shmem_unpin_map()`, `shmem_read_to_iosys_map()`, `shmem_read()`, and `shmem_write()`. Internally, `__shmem_rw()` abstracts page iteration and read/write copying.

## Control Flow
Data creation allocates a shmem file, maps it, copies input data, and unmaps on success or failure. GEM-object creation reads object pages into a shmem file. Pinning uses `shmem_read_mapping_page_gfp()` page by page, maps pages into a virtually contiguous range, and unpinning releases that mapping. Reads and writes walk file pages from the given offset and copy to/from linear buffers or `iosys_map`.

## Dependencies
It depends on Linux shmem/tmpfs helpers, `struct file`, page mapping APIs, `vmap`/`vunmap`, i915 GEM object page access, and `iosys_map` copy helpers.

## Integration Points
GuC ADS code uses `shmem_read_to_iosys_map()` to copy default engine state into GuC-visible memory. Other GT and firmware paths can use the helpers to persist or transport generated binary data through shmem files.

## Risks
Offset/length handling must not read past file size or page boundaries. Mapping many pages can fail under memory pressure. Callers must unpin mappings and release shmem files to avoid leaks.

## Test/Build Signals
Build signal is exported helper availability. Runtime coverage is provided by `st_shmem_utils.c`, which verifies a basic create/read path.
