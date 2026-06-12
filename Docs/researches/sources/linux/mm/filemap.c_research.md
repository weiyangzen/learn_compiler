# Research: sources/linux/mm/filemap.c

## Purpose

`filemap.c` is the core generic page-cache implementation for normal file-backed mappings. It manages folio insertion/removal in `address_space::i_pages`, writeback and error accounting, folio wait queues and locking, page-cache lookup and batching, buffered reads, direct-I/O cache invalidation, generic buffered writes, mmap fault handling, splice reads, hole/data seeking, folio release, inode invalidation, and optional `cachestat` syscall support.

## Important APIs/Data Structures

- `struct address_space` and its `i_pages` XArray are the central mapping and page-cache index.
- `struct folio` is the primary cached-memory unit; this file handles both order-0 and large folios.
- Page-cache mutation helpers include `__filemap_add_folio()`, `filemap_add_folio()`, `__filemap_remove_folio()`, `filemap_remove_folio()`, and `delete_from_page_cache_batch()`.
- Writeback helpers include `filemap_fdatawrite_range()`, `filemap_flush_range()`, `filemap_fdatawait_range()`, `filemap_write_and_wait_range()`, `__filemap_set_wb_err()`, and `file_check_and_advance_wb_err()`.
- Wait/lock helpers include `pagecache_init()`, `folio_wait_bit_common()`, `folio_unlock()`, `folio_end_read()`, `folio_end_writeback()`, `__folio_lock()`, `__folio_lock_killable()`, and `__folio_lock_or_retry()`.
- Lookup/batch APIs include `filemap_get_entry()`, `__filemap_get_folio_mpol()`, `find_get_entries()`, `find_lock_entries()`, `filemap_get_folios()`, `filemap_get_folios_contig()`, `filemap_get_folios_tag()`, and `filemap_get_folios_dirty()`.
- Read/write/mmap entry points include `filemap_read()`, `generic_file_read_iter()`, `filemap_splice_read()`, `filemap_fault()`, `filemap_map_pages()`, `generic_file_mmap()`, `generic_file_direct_write()`, `generic_perform_write()`, `__generic_file_write_iter()`, and `generic_file_write_iter()`.

## Control Flow

Insertion charges memory cgroups, locks the new folio, stores it into `mapping->i_pages` with conflict/shadow-entry handling, updates page accounting and LRU state, and activates workingset refault metadata when appropriate. Removal requires locked folios, unaccounts file/shmem/kernel-file statistics, clears XArray entries or stores shadow entries, updates inode LRU state for shrinkable mappings, and drops folio references.

Writeback flows start with range-based `filemap_writeback()`, wait by scanning writeback-tagged folios, and report errors through legacy mapping flags and `errseq_t` cursors. Folio waiters use a hashed wait-queue table initialized by `pagecache_init()`, with shared, exclusive, and drop-reference wait modes plus fairness handoff for page locks.

Buffered reads gather contiguous folios with `filemap_get_pages()`, trigger sync or async readahead, instantiate missing folios through `filemap_create_folio()`, read non-uptodate folios with `a_ops->read_folio`, then copy folio contents into the caller's iterator while respecting `i_size`. Direct reads first run filesystem `direct_IO` after writeback waiting and may fall back to buffered reads for short non-DAX cases.

Mmap faults look up or create cache folios, coordinate with readahead, lock folios while possibly dropping the fault lock, read non-uptodate data synchronously, recheck file size, and return locked pages to the fault core. Fault-around mapping scans uptodate folios and installs PTE ranges or PMD mappings where large folios and file size permit.

Writes perform privilege/time updates, choose direct or buffered write paths, invalidate cache around direct I/O, and for buffered writes loop through filesystem `write_begin`/`write_end`, atomic iterator copies, dirty throttling, and retry/fault-in behavior for short copies.

## Dependencies

This file depends on XArray, folio and page-cache APIs, writeback control, readahead, filesystem address-space operations, VFS file/inode helpers, memcg accounting, LRU/workingset infrastructure, swap/shmem/DAX handling, rmap and mmap fault helpers, pipe/splice support, sysctl registration, usercopy, direct I/O, buffer-head fallback release, PSI/delay accounting, and architecture cache/TLB interfaces.

## Integration Points

Most filesystems integrate with this file by using generic `read_iter`, `write_iter`, mmap VM ops, page-cache lookup helpers, writeback wait helpers, and invalidation routines. Filesystem `address_space_operations` provide `read_folio`, `readahead`, `write_begin`, `write_end`, `direct_IO`, `release_folio`, and partial-uptodate hooks consumed here. VM fault handling calls `filemap_fault()` and `filemap_map_pages()` through `generic_file_vm_ops`. Optional `cachestat` integrates with fd lookup, permission checks, shadow entries, and workingset metadata.

## Risks

Concurrency is the largest risk. XArray entries can be folios, siblings, shadow entries, swap entries, or DAX-like values, and lookup code must pin/revalidate under RCU. Truncation and hole punching require `invalidate_lock` discipline so newly instantiated folios do not race block invalidation. Large folios create alignment, range, and file-size boundary hazards, especially in fault-around and batch lookup paths. Writeback error reporting straddles legacy mapping flags and `errseq_t`, so callers must use the right wait/check helper. The visible duplicated `if (mapping_shrinkable(mapping))` in `filemap_remove_folio()` is harmless as written only if the nested statement remains identical, but it is suspicious and should be treated as a maintenance risk.

## Test/Build Signals

Build coverage changes with `CONFIG_MMU`, `CONFIG_MIGRATION`, `CONFIG_CACHESTAT_SYSCALL`, `CONFIG_SWAP`, transparent huge page support, and DAX/shmem features. Runtime signals include tracepoints for add/remove/get-pages/fault/map-pages/writeback errors, sysctl registration for `vm/page_lock_unfairness`, `cachestat` syscall return codes, direct-I/O stale page-cache critical warnings, and `WARN_ON()`/`VM_BUG_ON_FOLIO()` checks for invalid page-cache state.
