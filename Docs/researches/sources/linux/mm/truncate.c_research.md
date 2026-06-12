# Research: sources/linux/mm/truncate.c

## Purpose

`truncate.c` removes, invalidates, launders, and trims folios from address spaces. It implements page-cache truncation for file size changes and hole punching, best-effort invalidation of clean cache, stronger invalidation that unmaps mapped folios, shadow/exceptional entry cleanup, partial-folio zeroing/splitting, and helpers used by filesystems when inode size changes.

## Important APIs/Data Structures

- Exceptional entry cleanup: `clear_shadow_entries()` and `truncate_folio_batch_exceptionals()` operate on `mapping->i_pages` XArray values.
- Folio cleanup/removal: `folio_invalidate()`, `truncate_cleanup_folio()`, `truncate_inode_folio()`, `truncate_inode_partial_folio()`, and `generic_error_remove_folio()`.
- Eviction/invalidation: `mapping_evict_folio()`, `mapping_try_invalidate()`, `invalidate_mapping_pages()`, `folio_unmap_invalidate()`, `invalidate_inode_pages2_range()`, and `invalidate_inode_pages2()`.
- Truncation entry points: `truncate_inode_pages_range()`, `truncate_inode_pages()`, `truncate_inode_pages_final()`, `truncate_pagecache()`, `truncate_setsize()`, and `truncate_pagecache_range()`.
- Extension helper: `pagecache_isize_extended()` handles the folio straddling the old EOF after i_size growth.
- Data structures are `struct address_space`, `struct folio`, `struct folio_batch`, XArray indices, inode locks, and filesystem `address_space_operations`.

## Control Flow

`truncate_inode_pages_range()` is the main range removal engine. It computes full-page indices inside the byte range, performs a first nonblocking pass with `find_lock_entries()` to clean and delete locked folios in batch, removes exceptional entries, then handles partial start/end folios with `truncate_inode_partial_folio()`. Partial handling waits for writeback, zeroes the invalid byte range unless the mapping is inaccessible, calls filesystem invalidation, and tries to split large folios at range boundaries. A final pass waits on writeback and removes any remaining folios or exceptional entries until the range is gone.

`truncate_pagecache()` wraps file truncation by unmapping pages beyond the new EOF, truncating page cache, then unmapping again to catch private COW pages created during the race window. `truncate_setsize()` writes the new inode size, calls `pagecache_isize_extended()` on growth, and then truncates page cache. `truncate_pagecache_range()` handles hole punching by unmapping the fully covered inner page range without removing private COW pages, then calling `truncate_inode_pages_range()`.

Best-effort invalidation uses `mapping_try_invalidate()`: it locks found entries, removes clean unused folios via `mapping_evict_folio()`, deactivates folios that could not be removed to help reclaim, clears shadow entries, and returns the number of invalidated indices. Strong invalidation uses `invalidate_inode_pages2_range()`: it unmaps mapped folios, waits for writeback, launders dirty folios through filesystem callbacks, releases private data, removes the folio from the page cache, and returns `-EBUSY` if any folio cannot be invalidated.

`truncate_inode_pages_final()` marks the mapping exiting, cycles the XArray lock to synchronize with lockless tree modifications that did not observe the exiting bit, then truncates from offset zero.

## Dependencies

The file depends on page-cache/XArray APIs, DAX and shmem exceptional-entry handling, highmem zeroing helpers, rmap unmapping, filesystem `address_space_operations` (`invalidate_folio`, `launder_folio`, `free_folio`), workingset shadow updates, inode LRU management, writeback state, folio splitting, and swap-facing folio release paths through generic page-cache code.

## Integration Points

Filesystems call `truncate_setsize()`, `truncate_pagecache()`, `truncate_pagecache_range()`, and `truncate_inode_pages_final()` from setattr, block deallocation, hole punch, and eviction paths. Memory-failure handling uses `generic_error_remove_folio()`. Reclaim-related invalidation calls `invalidate_mapping_pages()` or `invalidate_inode_pages2()`. DAX and shmem have special exceptional-entry behavior: shmem generally handles its own entries, while DAX expects filesystem layout-breaking before truncation.

## Risks

- Truncation is intentionally two-pass and race-tolerant; removing one pass can leave folios behind under writeback, lock contention, or concurrent faults.
- Partial large folio handling must split or unmap carefully to preserve SIGBUS semantics beyond EOF and avoid discarding valid data.
- Filesystem callbacks can fail to release private data or launder dirty folios, causing `-EBUSY` and leaving cache behind.
- DAX exceptional entries should already be removed by filesystems; finding them during truncate triggers warnings and forced deletion to avoid infinite loops.
- `truncate_pagecache()` needs the second unmap for correctness against private COW races after inode size shrink.
- Shadow entry clearing must update workingset nodes and inode LRU state under the correct locks.

## Test/Build Signals

Coverage should include truncate shrink/grow, hole punching, final inode eviction, clean invalidation, `invalidate_inode_pages2()` with mapped and dirty folios, shmem, DAX, large folios, writeback races, and filesystem private-data callbacks. Runtime signals include no dirty data beyond EOF, correct zeroing after file extension within a block, no persistent exceptional entries causing truncate loops, expected `-EBUSY` when invalidation cannot release a folio, and stable page-cache/XArray accounting after batched deletes.
