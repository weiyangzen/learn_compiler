# Research: sources/linux/fs/nilfs2/page.c

## Purpose

`page.c` implements NILFS-specific folio and buffer-head management. It supports grabbing metadata/data buffers, copying buffers and folios between original and shadow caches, clearing dirty state safely, debugging folio state, and locating uncommitted delayed extents.

This file is a lower-level utility layer used by metadata handling, segment construction, recovery, and shadow-map workflows.

## Important APIs/Data Structures

- `NILFS_BUFFER_INHERENT_BITS` selects buffer state bits preserved during copy operations.
- `nilfs_grab_buffer()` gets or creates a folio buffer for a logical block offset and sets its block device.
- `nilfs_forget_buffer()` clears dirty, mapped, uptodate, async, NILFS, and delay states from one buffer and updates folio state.
- `nilfs_copy_buffer()` copies one buffer's data and selected state into another buffer.
- `nilfs_folio_buffers_clean()` returns true when no buffer in a folio is dirty.
- `nilfs_folio_bug()` prints diagnostic state for a folio and its buffers.
- `nilfs_copy_dirty_pages()` copies all dirty folios from one address space to another and preserves dirty buffer state.
- `nilfs_copy_back_pages()` moves or overwrites folios from a shadow cache back to an original cache.
- `nilfs_clear_dirty_pages()` iterates dirty-tagged folios and clears their working dirty state.
- `nilfs_clear_folio_dirty()` clears folio and buffer dirty/uptodate/mapped/NILFS state when buffers are not busy.
- `nilfs_page_count_clean_buffers()` counts clean buffers over a byte range in a folio.
- `__nilfs_clear_folio_dirty()` clears the page-cache dirty tag and folio dirty state.
- `nilfs_find_uncommitted_extent()` finds contiguous delayed buffers at or after a block offset.

## Control Flow

Buffer acquisition maps a block offset to a folio index, grabs the folio, creates buffer heads if needed, waits on the target buffer, and returns it with the folio still locked for the caller's completion path.

Copy paths lock source and destination buffers, copy selected buffer state, copy folio contents, and synchronize folio uptodate and mapped-to-disk flags. Dirty-page copying scans by `PAGECACHE_TAG_DIRTY`; copy-back scans all folios in a shadow mapping and either overwrites an existing destination folio or transfers the xarray entry.

Dirty clearing first checks whether buffer heads are referenced or locked. If busy buffers are found, it invalidates buffer-head LRUs once and retries. If buffers remain busy after that, it leaves the folio state intact. Otherwise, it clears buffer flags and folio flags and removes the dirty xarray mark.

Uncommitted extent search walks contiguous cached folios, locks each folio, scans buffer-delay bits in block order, and stops once a delayed extent ends.

## Dependencies

The file includes the listed `nilfs.h`, `page.h`, and `mdt.h`, plus Linux folio, buffer-head, writeback, swap, bitops, highmem, and xarray/page-cache helpers. It depends on `page.h` for NILFS buffer bits and declarations, and on `nilfs.h` for inode/address-space context.

## Integration Points

- `mdt.h` and metadata implementations use buffer grabbing, dirty clearing, and shadow-cache copy behavior.
- `segment.c` relies on `nilfs_folio_buffers_clean()` and `__nilfs_clear_folio_dirty()` when preparing, completing, or aborting log writes.
- `recovery.c` uses page write helpers and dirty marking around recovered data blocks.
- `page.h` exposes these utilities to the rest of NILFS.

## Risks

- Folio locking and buffer locking order is critical. Copy and clear paths assume callers provide locked folios where documented.
- `nilfs_copy_back_pages()` manipulates address-space xarrays directly; accounting and dirty tags must remain consistent when moving folios between mappings.
- Dirty clearing skips busy buffers after one LRU invalidation. Callers must tolerate dirty state remaining when external references exist.
- `__nilfs_clear_folio_dirty()` clears xarray dirty tags manually; mismatches with folio dirty state would break writeback discovery.
- `nilfs_find_uncommitted_extent()` depends on buffer-delay flags being present and ordered. Folios without buffers terminate an already discovered extent.
- `NILFS_FOLIO_BUG()` expands to diagnostics plus `BUG()`, so inconsistent internal state becomes a hard failure.

## Test/Build Signals

- Build signals include compatibility with current folio APIs, buffer-head flags, and xarray page-cache marks.
- Runtime signals include clean segment writeback completion, shadow-map copy/restore preserving data, and no stuck dirty tags after successful log writes.
- Stress tests should cover block sizes below page size, highmem folios, delayed-write extents, busy-buffer invalidation, and GC shadow-cache copy-back.
