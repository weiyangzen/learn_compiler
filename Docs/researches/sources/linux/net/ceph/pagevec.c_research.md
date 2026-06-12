# Research: sources/linux/net/ceph/pagevec.c

## Purpose

`pagevec.c` provides Ceph helper routines for allocating, releasing, dirtying, copying from, and zeroing arrays of `struct page *`. These helpers support OSD message data buffers and returned page vectors used by higher-level Ceph clients.

## Important APIs and Data Structures

- `ceph_alloc_page_vector()` allocates an array of page pointers and one page for each entry.
- `ceph_release_page_vector()` frees pages allocated by `ceph_alloc_page_vector()` and then frees the pointer array.
- `ceph_put_page_vector()` drops references to existing pages, optionally marking each dirty first, and frees the pointer array with `kvfree()`.
- `ceph_copy_from_page_vector()` copies a byte range from the page vector into a linear destination buffer.
- `ceph_zero_page_vector_range()` zeroes a byte range across one or more pages.

## Control Flow

Allocation first allocates the pointer array, then fills it page by page. If a page allocation fails, it calls `ceph_release_page_vector()` on the partially populated array. Release iterates over the given count and frees each page at order zero. Put iterates over externally referenced pages, optionally calls `set_page_dirty_lock()`, drops each page ref with `put_page()`, and releases the array.

Copying computes the offset within the first page and walks page entries, copying the minimum of remaining page space and total bytes left until the linear destination is filled. Zeroing handles a leading partial page, any full middle pages, and a trailing partial page with `zero_user_segment()`.

## Dependencies

The file depends on kernel page allocation/free APIs, `struct page`, page dirtying, page address access, `zero_user_segment()`, slab/kvfree allocation, Ceph debug macros, and page-size constants.

## Integration Points

`osd_client.c` uses page vectors for OSD read replies, notify ids and payload replies, list-watchers results, copy-from encoded payloads, and message data ownership transfer. The helpers are exported for Ceph filesystem/block code that needs page-backed OSD payloads.

## Risks

Callers must match ownership model to the correct release routine: allocated pages use `ceph_release_page_vector()`, borrowed/refcounted pages use `ceph_put_page_vector()`. `ceph_copy_from_page_vector()` starts at `pages[0]` regardless of the absolute `off` page index, so `off` is relative to the vector start. Bounds are not checked against the vector length in copy or zero helpers. `page_address()` assumes the pages are directly addressable in this configuration.

## Test and Build Signals

Build requires page allocation, dirtying, and zeroing APIs. Useful tests include allocation failure cleanup, release of partial vectors, dirty put behavior, copy ranges starting at nonzero offsets and crossing pages, zero ranges with head/full/tail combinations, and callers verifying vector size before copy or zero operations.
