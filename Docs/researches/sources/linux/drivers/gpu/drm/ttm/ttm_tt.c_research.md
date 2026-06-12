# Research: sources/linux/drivers/gpu/drm/ttm/ttm_tt.c

## Purpose
Manages TTM translation tables: page directory allocation, population/unpopulation, swap-in/swap-out, backup storage, and TT kmap iteration for TTM buffer objects.

## Important APIs and Data Structures
Core APIs include `ttm_tt_create()`, `ttm_tt_init()`, `ttm_sg_tt_init()`, `ttm_tt_fini()`, `ttm_tt_destroy()`, `ttm_tt_populate()`, `ttm_tt_unpopulate()`, `ttm_tt_swapin()`, `ttm_tt_swapout()`, `ttm_tt_restore()`, `ttm_tt_mgr_init()`, `ttm_kmap_iter_tt_init()`, `ttm_tt_pages_limit()`, and `ttm_tt_setup_backup()`. Important data includes `ttm_tt`, DMA and SG page arrays, global page-limit counters, and backup file storage.

## Control Flow
Creation selects a TT implementation from the BO device or falls back to plain TT allocation, then initializes fields and optional zeroing. Population enforces page limits, delegates to the pool or driver callback, updates counters, and handles decrypted/shared memory constraints. Swapout creates or uses backup storage, writes pages to shmem, unpopulates, and marks swapped state. Swapin reads pages back from backup storage and restores populated state. Destruction unpopulates if needed and frees page arrays.

## Dependencies
Depends on Linux shmem, files, debugfs, cache helpers, confidential-computing platform checks, TTM backup/BO/pool internals, and DRM device/print/util APIs.

## Integration Points
Resource managers and BO migration use this file when memory placements require TT backing. `ttm_resource.c` can create TT kmap iterators for mapped access.

## Risks
Page-limit accounting must stay balanced across allocation failures. Swap I/O and backup file lifetime are error-prone. DMA32 limits, encrypted memory handling, and SG page directory setup affect platform compatibility.

## Test and Build Signals
Signals include TTM tests for TT create/destroy, populate/unpopulate, swap round trips, backup setup, page-limit shrink debugfs behavior, and kmap iteration over populated pages.
