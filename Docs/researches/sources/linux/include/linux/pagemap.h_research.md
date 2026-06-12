# Research: sources/linux/include/linux/pagemap.h

## Purpose
Provides the core page-cache and address-space interface for filesystems and MM code. It declares writeback/invalidation APIs, address-space flag helpers, folio allocation and lookup helpers, folio private-data and locking helpers, dirty/writeback state transitions, readahead control, and offset conversion utilities.

## Important APIs/Data Structures
Major APIs include `invalidate_mapping_pages()`, `invalidate_inode_pages2*()`, `filemap_fdatawrite*()`, `filemap_fdatawait*()`, `filemap_write_and_wait*()`, `mapping_set_error()`, `filemap_set_wb_err()`, `filemap_check_wb_err()`, and page-cache lookup helpers around `__filemap_get_folio()`. `enum mapping_flags` defines address-space state bits such as `AS_UNEVICTABLE`, `AS_EXITING`, `AS_STABLE_WRITES`, `AS_INACCESSIBLE`, and folio order fields. `fgf_t` flags control folio lookup/create behavior. `struct readahead_control`, `struct wait_page_key`, and `struct wait_page_queue` model readahead and waitqueue state.

## Control Flow
Inline helpers mostly gate fast paths. Writeback errors are ignored when zero, otherwise recorded in mapping errseq, superblock errseq, and legacy flags. Folio order setters clamp min/max orders to supported THP/page-cache limits and encode them into mapping flags. Lookup wrappers compose `FGP_*` flags before calling `__filemap_get_folio()` or `pagecache_get_page()`. Readahead iteration advances `_index`, `_nr_pages`, and `_batch_count`, then loads locked folios from the mapping xarray.

## Dependencies
Includes MM, filesystem, highmem, user access, GFP, bit operations, hardirq, and hugetlb inline headers. It relies heavily on `struct address_space`, `struct inode`, `struct folio`, xarray APIs, errseq, page flags, wait queues, and file readahead state.

## Integration Points
Filesystems use this header for write_begin folio acquisition, cache invalidation, writeback synchronization, dirty accounting, and readahead. Direct I/O paths use range writeback checks. MM fault paths use folio locking, offset conversion, and page-cache lookup helpers.

## Risks
Many helpers have locking and lifetime preconditions: folio lock ordering, mapping stability, active inode constraints for non-atomic flag updates, and reference requirements while waiting. Folio order encoding is THP-dependent and can silently clamp. Misusing `FGP_CREAT`, `FGP_NOWAIT`, or `FGP_STABLE` changes allocation and blocking behavior.

## Test/Build Signals
Build coverage should include THP, read-only file THP, migration, NUMA, highmem, and non-THP configurations. Runtime signals include page-cache lookup/create behavior, writeback error propagation to fsync, readahead progression, folio lock wait behavior, and direct-I/O writeback avoidance.
