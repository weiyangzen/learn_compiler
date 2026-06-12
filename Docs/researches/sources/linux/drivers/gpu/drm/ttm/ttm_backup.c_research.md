# Research: sources/linux/drivers/gpu/drm/ttm/ttm_backup.c

## Purpose
This file provides shmem-backed page backup storage for TTM swap/shrink flows. It converts page indices to nonzero handles, writes pages into a shmem file, restores pages from handles, drops individual backups, reports approximate swap capacity, and creates/finalizes backup files.

## Important APIs/Data Structures
Exported or externally used functions include `ttm_backup_drop()`, `ttm_backup_copy_page()`, `ttm_backup_backup_page()`, `ttm_backup_fini()`, `ttm_backup_bytes_avail()`, and `ttm_backup_shmem_create()`. It uses `struct file`, `struct address_space`, `struct folio`, `struct page`, shmem helpers, and handle/index conversion helpers.

## Control Flow
Backup creation calls `shmem_file_setup()`. Backing up a page reads or creates the target shmem folio, locks and dirties it, copies page contents into the folio page, returns an index-derived handle, and optionally starts best-effort writeout. Restore reads the folio for a handle and copies it into the destination page. Drop truncates the shmem page range corresponding to a handle. Finalization simply `fput()`s the file.

## Dependencies
The file depends on Linux shmem, folio, swap accounting, page copy helpers, and TTM backup header declarations.

## Integration Points
`ttm_pool.c` uses these helpers for partial TT backup/restore and purge flows. `ttm_bo_shrink()` and `ttm_bo_swapout()` reach this layer indirectly through TT and pool backup operations.

## Risks
Handle `0` is reserved as an error/sentinel value, so all conversions add or subtract one. Writeout errors are intentionally dropped because immediate writeback is best effort. `ttm_backup_bytes_avail()` is approximate and depends on shmem eventually being swapped out.

## Test/Build Signals
No direct KUnit test in this subset targets this file, but `ttm_tt_test.c` and validation swapout tests exercise shmem-backed swap behavior indirectly.
