# Research: sources/linux/include/drm/ttm/ttm_backup.h

## Purpose
Declares TTM backup storage helpers for saving pages into shmem-backed storage and representing backed-up pages as opaque handles in page arrays.

## Important APIs/Data Structures
Inline helpers convert between handles and intentionally invalid tagged `struct page *` values: `ttm_backup_handle_to_page_ptr`, `ttm_backup_page_ptr_is_handle`, and `ttm_backup_page_ptr_to_handle`. External APIs drop, copy, back up, finalize, query available bytes, and create backup shmem files.

## Control Flow
A page can be backed up to a shmem file, its array slot replaced by a tagged handle, later copied back to a destination page or dropped, and the backup file finalized when no longer needed.

## Dependencies
Depends on MM and shmem types, including `struct file`, `struct page`, `pgoff_t`, `loff_t`, and GFP flags.

## Integration Points
Integrates with TTM TT and pool backup/restore paths for memory pressure, swap-like eviction, or page preservation without keeping every page resident.

## Risks
Tagged page pointers must never be treated as real pages. Handle conversion assumes alignment leaves the low bit free, and backup/drop calls must keep shmem lifetime consistent.

## Test/Build Signals
Build signals are prototype matches with backup implementation. Runtime signals include successful backup/restore copies, accurate available-byte accounting, and no dereference of tagged handles.
