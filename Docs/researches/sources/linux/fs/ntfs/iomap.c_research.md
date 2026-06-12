# Research: sources/linux/fs/ntfs/iomap.c

## Purpose

`iomap.c` adapts NTFS resident and non-resident file data to Linux iomap read, write, direct I/O, page-mkwrite, zeroing, seeking, and writeback operations. It translates NTFS attribute records and runlists into `struct iomap` extents, while preserving NTFS initialized-size semantics and delayed/allocation behavior.

The file is the main bridge between VFS/iomap data paths and NTFS storage metadata in this work item.

## Important APIs/Data Structures

- Exported operation tables:
  - `ntfs_read_iomap_ops`
  - `ntfs_write_iomap_ops`
  - `ntfs_seek_iomap_ops`
  - `ntfs_page_mkwrite_iomap_ops`
  - `ntfs_dio_iomap_ops`
  - `ntfs_writeback_ops`
  - `ntfs_iomap_folio_ops`
- `ntfs_dio_zero_range()` issues sector-aligned zeroout directly to the block device.
- Internal iomap flag bits:
  - `NTFS_IOMAP_FLAGS_BEGIN`
  - `NTFS_IOMAP_FLAGS_DIO`
  - `NTFS_IOMAP_FLAGS_MKWRITE`
  - `NTFS_IOMAP_FLAGS_WRITEBACK`
- Resident mapping uses `IOMAP_INLINE` backed by an allocated page copied from the resident attribute value.
- Non-resident mapping uses `ni->runlist` to produce `IOMAP_MAPPED`, `IOMAP_HOLE`, `IOMAP_DELALLOC`, or `IOMAP_UNWRITTEN`.
- `ntfs_zero_iomap_folio_ops` adds `iomap_valid` checking for stale delayed-allocation zeroing.

## Control Flow

Read path:

1. `ntfs_read_iomap_begin()` calls `__ntfs_read_iomap_begin(..., need_unwritten=true)`.
2. Resident attributes go through `ntfs_read_iomap_begin_resident()`: find the attribute in the MFT record, clamp resident length to `initialized_size` and `i_size`, allocate a zeroed page, copy inline data, and return `IOMAP_INLINE`.
3. Non-resident attributes go through `ntfs_read_iomap_begin_non_resident()`: convert file offset to VCN and cluster offset, lock the runlist, map VCN to LCN, choose an iomap type, compute length from the runlist element, and cap mappings around `initialized_size` when required.
4. `ntfs_read_iomap_end()` releases the temporary inline page for resident mappings.

Seek and zero path:

1. `ntfs_seek_iomap_begin()` calls the common read mapper with `need_unwritten=false` so preallocated regions beyond `initialized_size` are treated as mapped for seek semantics.
2. `ntfs_zero_range()` calls `iomap_zero_range()` using `ntfs_zero_read_iomap_ops` and `ntfs_zero_iomap_folio_ops`.
3. `ntfs_iomap_valid()` rejects stale cached delalloc mappings if the runlist no longer maps the VCN to `LCN_DELALLOC`.
4. `ntfs_zero_read_iomap_end()` returns `-EPERM` if zeroing sees a stale iomap.

Buffered write path:

1. `ntfs_write_iomap_begin()` calls `__ntfs_write_iomap_begin()` with `NTFS_IOMAP_FLAGS_BEGIN`.
2. The common begin function rejects shutdown volumes, expands the attribute if the write extends past `data_size`, and dispatches resident vs non-resident.
3. Resident writes copy the current resident value into a temporary inline page and finish in `ntfs_write_iomap_end_resident()`, which copies modified inline data back into the MFT attribute and marks the MFT record dirty.
4. Non-resident simple writes may extend initialized size, lock `mrec_lock`, map/remap runlist entries, create `LCN_DELALLOC` runs for holes, reserve dirty clusters, and zero boundary clusters when partial cluster exposure would otherwise leak stale data.

Direct I/O, page-mkwrite, delayed allocation, and writeback:

1. `ntfs_dio_iomap_begin()` and `ntfs_page_mkwrite_iomap_begin()` call the shared write begin with mode-specific flags.
2. `ntfs_write_da_iomap_begin_non_resident()` calls `ntfs_attr_map_cluster()` to allocate/map clusters, chooses mapped/hole iomap type, sets `IOMAP_F_NEW` when allocation occurred, and handles zeroing or delayed-deallocation accounting.
3. Page-mkwrite extends initialized size after mapping when the mapped range reaches beyond current `initialized_size`.
4. `ntfs_writeback_range()` refreshes `wpc->iomap` when the folio range falls outside the cached mapping, then adds the folio to the ioend.

## Dependencies

- Kernel/iomap interfaces: `struct iomap`, `struct iomap_ops`, `struct iomap_write_ops`, `struct iomap_writeback_ops`, `iomap_zero_range()`, `iomap_add_to_ioend()`, `iomap_ioend_writeback_submit()`, folio helpers, and block zeroout.
- NTFS headers: `attrib.h`, `mft.h`, `ntfs.h`, and `iomap.h`.
- NTFS inode state from `inode.h`: `NTFS_I()`, `NInoNonResident()`, `NInoAttr()`, `mrec_lock`, `runlist`, `initialized_size`, `allocated_size`, `data_size`, and `i_dealloc_clusters`.
- Runlist and allocation helpers such as `ntfs_attr_vcn_to_rl()`, `__ntfs_attr_find_vcn_nolock()`, `ntfs_map_runlist()`, `ntfs_map_runlist_nolock()`, `ntfs_runlists_merge()`, `ntfs_available_clusters_count()`, `ntfs_attr_map_cluster()`, `ntfs_hold_dirty_clusters()`, and `ntfs_release_dirty_clusters()`.
- Attribute/MFT helpers such as `ntfs_attr_get_search_ctx()`, `ntfs_attr_lookup()`, `ntfs_attr_put_search_ctx()`, `ntfs_attr_expand()`, `ntfs_attr_set_initialized_size()`, `ntfs_extend_initialized_size()`, and `mark_mft_record_dirty()`.

## Integration Points

- Provides the operation tables declared in `iomap.h` for use by file operations, address-space operations, direct I/O, page fault write handling, seek, zero range, and writeback code.
- Integrates with NTFS allocation by turning holes into `LCN_DELALLOC` during buffered writes and using `ntfs_attr_map_cluster()` for delayed-allocation realization.
- Integrates with MFT attribute storage for resident data through search contexts and dirty MFT record marking.
- Uses initialized-size rules to coordinate user-visible zeroing, direct I/O zeroout, and unwritten extent reporting.

## Risks

- Lock ordering is delicate. Several paths lock `mrec_lock` and `runlist.lock`, and some helper calls expect those locks to be held or released on return.
- Resident inline mappings allocate temporary pages; every begin path that succeeds must pair with an end path that frees the page.
- NTFS has only a single initialized-size boundary, not arbitrary unwritten extents. Incorrect `need_unwritten` use can make seek or zero-range treat preallocation as holes.
- Partial-cluster writes before `initialized_size` require zeroing cluster edges to avoid exposing stale disk data.
- `ntfs_iomap_valid()` only validates delalloc state; callers relying on cached iomaps for other state transitions need separate protection.
- Error paths in allocation and zeroing must release dirty-cluster reservations or delayed-deallocation accounting can drift.

## Test/Build Signals

- Build signals include successful compilation against current iomap APIs and exported operation table names matching `iomap.h`.
- Functional signals should include buffered read/write of resident and non-resident files, writes crossing resident/non-resident boundaries, direct I/O alignment errors, mmap page-mkwrite, writeback after delayed allocation, seek data/hole behavior over preallocated ranges, and zero-range over delayed-allocation mappings.
- Data-integrity tests should check reads beyond `initialized_size`, partial-cluster writes, truncation races on resident data, and stale iomap invalidation during zeroing.
