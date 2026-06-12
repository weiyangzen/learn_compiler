# Research: sources/linux/mm/shmem.c

## Purpose

`shmem.c` implements Linux tmpfs/shmem: a RAM-backed filesystem that can use swap, enforce tmpfs size and inode limits, serve shared anonymous mappings, and provide the internal tmpfs mount used by kernel callers. With `CONFIG_SHMEM`, it is much more than ramfs: it tracks allocated and swapped pages, handles folios in the page cache XArray, supports hole punching and fallocate, cooperates with quotas, userfaultfd, NUMA mempolicy, transparent huge pages, xattrs, casefolding, export operations, and mount option parsing. Without `CONFIG_SHMEM`, the file falls back to a tiny ramfs-based tmpfs implementation plus common helpers for creating shmem-backed files.

## Important APIs and Data Structures

Major internal data structures include `struct shmem_falloc` for coordinating fallocate and page faults through `inode->i_private`, and `struct shmem_options` for parsed mount context state such as block/inode limits, owner, mode, huge-page policy, `noswap`, quota types, quota hard limits, and optional Unicode encoding. Per-filesystem state is in `struct shmem_sb_info` from `linux/shmem_fs.h`; per-inode state is in `struct shmem_inode_info` and is reached through `SHMEM_I(inode)`.

Important exported or externally visible APIs include `shmem_mapping()`, `vma_is_shmem()`, `vma_is_anon_shmem()`, `shmem_inode_acct_blocks()`, `shmem_recalc_inode()`, `shmem_charge()`, `shmem_uncharge()`, `shmem_add_to_page_cache()`, `shmem_partial_swap_usage()`, `shmem_swap_usage()`, `shmem_unlock_mapping()`, `shmem_truncate_range()`, `shmem_unuse()`, `shmem_writeout()`, `shmem_hpage_pmd_enabled()`, `shmem_allowable_huge_orders()`, `shmem_get_folio()`, `shmem_get_unmapped_area()`, `shmem_lock()`, `shmem_init_fs_context()`, `shmem_init()`, `shmem_kernel_file_setup()`, `shmem_file_setup()`, `shmem_file_setup_with_mnt()`, `shmem_zero_setup()`, `shmem_zero_setup_desc()`, `shmem_read_folio_gfp()`, and `shmem_read_mapping_page_gfp()`.

The primary operation tables are `shmem_aops`, `shmem_file_operations`, `shmem_inode_operations`, `shmem_dir_inode_operations`, `shmem_special_inode_operations`, `shmem_ops`, `shmem_vm_ops`, `shmem_anon_vm_ops`, `shmem_fs_context_ops`, and `shmem_fs_type`.

## Control Flow

The hot path is `shmem_get_folio_gfp()`. It verifies the mapping, checks size limits, looks up the requested index in the mapping XArray, handles userfaultfd minor and missing faults, swaps in value entries through `shmem_swapin_folio()`, locks existing folios, or allocates new folios through `shmem_alloc_and_add_folio()`. Huge-folio allocation is governed by `shmem_allowable_huge_orders()` and `shmem_suitable_orders()`, then falls back to order-0 allocation when necessary.

Swap-out begins in `shmem_writeout()`: it rejects locked or `noswap` files, optionally splits large folios, allocates swap, updates inode accounting with `shmem_recalc_inode()`, adds the inode to `shmem_swaplist` for swapoff, replaces the page-cache folio with a swap value, and writes the folio through the swap layer. Swapoff uses `shmem_unuse()` to scan `shmem_swaplist`, pin each inode against eviction with `stop_eviction`, find matching swap entries, and call `shmem_swapin_folio()`.

Truncation and hole punching flow through `shmem_truncate_range()` and `shmem_undo_range()`, which remove folios and swap entries, handle partial folio zeroing or splitting, and reconcile inode block accounting. `shmem_fallocate()` handles both `FALLOC_FL_PUNCH_HOLE` and preallocation, using `inode->i_private` to make racing page faults wait and rolling back non-uptodate fallocated folios on error.

Filesystem setup starts in `shmem_init_fs_context()`, then mount parsing uses `shmem_parse_one()` and `shmem_parse_monolithic()`. `shmem_fill_super()` allocates and initializes `shmem_sb_info`, sets limits and operations, configures Unicode, xattrs, quotas, huge-page defaults, and creates the root inode. `shmem_init()` creates the inode cache, registers the quota format when enabled, registers the tmpfs filesystem, creates the internal `shm_mnt`, initializes sysfs, and sets transparent huge-page defaults.

## Dependencies

This file depends heavily on VFS, page cache/XArray, folios, swap, memcg, security hooks, file sealing, tmpfs quota infrastructure, POSIX ACLs, xattrs, Unicode/casefolding, NUMA mempolicy, userfaultfd, splice, and transparent huge-page code. Local includes are `swap.h` and `internal.h`. It directly integrates with `shmem_quota.c` through `shmem_quota_format` and `shmem_quota_operations` under `CONFIG_TMPFS_QUOTA`.

## Integration Points

Kernel subsystems call `shmem_file_setup*()` to create unlinked tmpfs files for shared memory objects, memfd-like users, and internal kernel objects. The MM fault path uses `shmem_vm_ops` and `shmem_anon_vm_ops`; mmap address selection uses `shmem_get_unmapped_area()`. Reclaim and swap use `shmem_writeout()` and `shmem_unuse()`. VFS reaches tmpfs through file, inode, directory, superblock, export, xattr, and fs-context operation tables. Sysfs exposes tmpfs features and shmem THP controls when configured.

## Risks

The main risks are race-sensitive. XArray entries can be replaced by folios or swap values while faults, truncation, swapin, and swapoff race. Large folio entries need careful alignment and splitting to avoid data corruption. Accounting must keep `info->alloced`, `info->swapped`, `mapping->nrpages`, quotas, and `used_blocks` consistent across error paths. `inode->i_private` is reused for fallocate coordination, so wakeup and lifetime rules are subtle. Huge-page policy combines global sysfs state, mount options, VMA hints, and boot parameters, making regression risk high around fallback and alignment. Quota and xattr paths may sleep, so they cannot be introduced into atomic contexts.

## Test and Build Signals

Useful build signals are coverage with `CONFIG_SHMEM`, `CONFIG_TMPFS`, `CONFIG_TMPFS_QUOTA`, `CONFIG_TRANSPARENT_HUGEPAGE`, `CONFIG_USERFAULTFD`, `CONFIG_NUMA`, `CONFIG_TMPFS_XATTR`, `CONFIG_TMPFS_POSIX_ACL`, `CONFIG_UNICODE`, and the tiny `!CONFIG_SHMEM` branch. Runtime signals include tmpfs mount/remount option tests, quota hard-limit tests, fallocate punch/preallocate tests, swapoff with tmpfs pages swapped out, mmap fault tests, memfd/shared anonymous mapping tests, userfaultfd missing/minor tests, THP sysfs and boot parameter tests, and xattr/casefold behavior on tmpfs.
