# Research: sources/linux/fs/ufs/util.c

## Purpose
This file implements shared UFS utility routines for multi-fragment buffer reads/releases, dirty/sync/forget handling, device number encoding in UFS inodes, and locked folio acquisition for page-cache-backed metadata/data updates.

## Important APIs/Data Structures
`_ubh_bread_()` allocates a standalone `struct ufs_buffer_head` and fills it with fragment buffers. `ubh_bread_uspi()` reuses the superblock-private `s_ubh` buffer for superblock reads. `ubh_brelse()`, `ubh_brelse_uspi()`, `ubh_mark_buffer_dirty()`, `ubh_sync_block()`, `ubh_bforget()`, and `ubh_buffer_dirty()` manage grouped buffers. `ufs_get_inode_dev()` and `ufs_set_inode_dev()` encode/decode special-device numbers. `ufs_get_locked_folio()` locates or reads a folio, locks it, and ensures buffer heads exist.

## Control Flow
Both read helpers reject sizes that are not fragment-aligned or exceed `UFS_MAXFRAG`, calculate fragment count, then read each fragment with `sb_bread()`. On partial failure, already acquired buffers are released. Release and dirty helpers iterate over the grouped buffer count. Device encoding branches by UFS state flavor: Sun and Sunx86 use SysV encoding when needed, while other variants use old device encoding; Sunx86 stores the value in a different direct-data slot.

`ufs_get_locked_folio()` first tries `filemap_lock_folio()`. If the folio is absent, it reads it with `read_mapping_folio()`, locks it, handles truncation races where `folio->mapping` became `NULL`, and creates empty buffers sized to `inode->i_blkbits` when missing.

## Dependencies
The file depends on Linux string/slab/buffer-head/page-cache APIs and UFS headers for byte-order helpers, private structures, and geometry masks. Device handling uses legacy and SysV encode/decode helpers.

## Integration Points
Superblock mounting and teardown use the `ubh_bread_uspi()` and release helpers. Cylinder group and allocation code use grouped-buffer dirty, sync, bitmap, and release behavior. Inode special-file creation and readback use the device encode/decode helpers. Page-cache modification paths use `ufs_get_locked_folio()` before manipulating buffer-backed folios.

## Risks
The grouped-buffer helpers must keep fragment counts, allocated buffers, and release paths consistent to avoid leaks or stale buffer use. `ubh_bread_uspi()` writes into a reusable buffer inside `uspi`, so callers must serialize access appropriately. Device encoding has flavor-specific compatibility risk. `ufs_get_locked_folio()` must handle read errors and truncate races without returning an unlocked live folio or leaking references.

## Test/Build Signals
Build signals include buffer-head and folio API compatibility. Runtime signals include mounting superblocks split across fragments, dirtying and syncing grouped buffers, creating and reading special device inodes on Sun/Sunx86 and non-Sun variants, and exercising page-cache reads while truncation may race.
