# Research: sources/linux/fs/dax.c

## Purpose
This file implements core filesystem DAX support for direct access persistent memory. It manages DAX XArray entries, locking and waitqueues, association between entries and device pages/folios, layout invalidation, writeback, direct iomap reads/writes, zeroing/unsharing, mmap page faults, synchronous fault completion, dedupe comparison, and remap preparation.

## Important APIs/Data Structures
- DAX XArray entries encode PFN plus flags: `DAX_LOCKED`, `DAX_PMD`, `DAX_ZERO_PAGE`, and `DAX_EMPTY`.
- `dax_lock_folio()`, `dax_unlock_folio()`, `dax_lock_mapping_entry()`, and `dax_unlock_mapping_entry()` expose entry locking around DAX pages.
- `grab_mapping_entry()` obtains or creates locked PTE/PMD-sized DAX entries and handles PMD-to-PTE downgrade cases.
- `dax_layout_busy_page_range()`, `dax_break_layout()`, and `dax_break_layout_final()` find pinned DAX pages, wait for them to become idle, and invalidate mappings.
- `dax_writeback_mapping_range()` flushes dirty DAX entries to the persistent domain.
- `dax_iomap_rw()`, `dax_zero_range()`, `dax_truncate_page()`, and `dax_file_unshare()` implement direct access data operations through iomap.
- `dax_iomap_fault()` and `dax_finish_sync_fault()` implement mmap fault insertion for PTE and PMD DAX mappings.
- `dax_dedupe_file_range_compare()` and `dax_remap_file_range_prep()` support dedupe/remap workflows.

## Control Flow
DAX entries live in `mapping->i_pages` as value entries. Entry locking sets the `DAX_LOCKED` bit under the XArray lock; waiters sleep on a hashed wait table keyed by XArray and aligned entry index. PTE entries are preferred over PMD entries when conflicts exist; PMD zero/empty entries can be downgraded when a PTE fault or operation needs finer granularity.

When inserting entries, the code associates real PFNs with an address_space and VMA address, tracks shared DAX folios for reflink/CoW cases, and marks dirty or towrite tags as needed. Writeback tags dirty entries, locks each entry, write-protects VMAs mapping the PFN range, flushes cachelines through `dax_flush()`, clears dirty state, and wakes waiters.

Iomap read/write maps device PFNs through `dax_direct_access()`, copies between persistent memory and iov_iter, handles holes by zeroing reads, invalidates mmap entries for new or CoW writes, copies edge data around unaligned CoW writes, and supports recovery writes after hardware poison. Fault handling obtains a locked DAX entry, asks the filesystem for an iomap, inserts zero pages for read faults on holes, inserts real PFNs for mapped storage, copies CoW data when required, and returns `VM_FAULT_NEEDDSYNC` for synchronous MAP_SYNC write faults that must be fsynced before PTE/PMD insertion.

## Dependencies
The file depends on XArray, iomap, DAX device operations, VM fault insertion helpers, reverse mapping and VMA interval trees, writeback control, mmu notifier behavior through unmap/writeprotect helpers, folios and ZONE_DEVICE pages, memory-failure-friendly copy helpers, page idle waits, tracepoints, inode/address_space state, and filesystem-provided iomap ops.

## Integration Points
DAX-capable filesystems call the exported helpers from their read/write, zero/truncate, unshare, fault, writeback, layout-breaking, dedupe, and remap paths. The VM integrates through `vmf_insert_page_mkwrite()`, `vmf_insert_folio_pmd()`, and `finish_fault()`. Persistent memory devices integrate through `dax_direct_access()`, `dax_flush()`, `dax_zero_page_range()`, and recovery-write helpers. Filesystem locking must serialize truncation, hole punching, and faults as documented by callers.

## Risks
The highest risks are concurrency and persistence ordering. Entry lock/wait wakeups must match the correct XArray and PMD-aligned index. Dirty tags must not be cleared before write-protecting mappings and flushing data. Layout breaking must prevent new GUP pins while detecting existing busy pages. PMD/PTE downgrade paths must adjust `mapping->nrpages` and folio association correctly. CoW and shared folio tracking must avoid stale mappings and preserve data around unaligned writes. Synchronous faults must not install writable mappings before required fsync completes.

## Test/Build Signals
Build signals include DAX, iomap, tracepoint, PMD DAX conditional paths, and exported GPL symbols. Runtime tests should cover DAX read/write over mapped, hole, and unwritten extents; mmap read/write faults; PMD fault fallback; MAP_SYNC synchronous faults; fsync/writeback persistence; truncate and punch-hole invalidation; busy page detection with GUP pins; CoW/reflink unshare and zeroing; hardware-poison recovery writes; dedupe compare; and stress with concurrent faults, writeback, truncation, and unmount cleanup.
