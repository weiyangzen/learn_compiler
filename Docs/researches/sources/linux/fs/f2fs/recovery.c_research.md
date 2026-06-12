# Research: sources/linux/fs/f2fs/recovery.c

## Purpose

`recovery.c` implements F2FS roll-forward recovery for fsynced data after an unclean shutdown. It scans the warm-node chain after the last checkpoint, identifies fsynced inode/node records, recovers missing inode pages and dentries, restores inode metadata and data block mappings, fixes write pointers, and writes a recovery checkpoint when needed.

## Important APIs/data structures

- `f2fs_space_for_roll_forward()` checks block and roll-forward-node budgets before allowing more fsync recovery state.
- `struct fsync_inode_entry` instances are allocated from `fsync_entry_slab` and track recovered inodes, the last fsync block address, and last dentry block address in lists.
- `find_fsync_dnodes()` scans recoverable warm-node blocks and builds the fsynced inode list.
- `recover_data()` performs the second pass, recovering inode metadata, dentries, and data blocks for entries found in the first pass.
- `do_recover_data()` handles xattrs, inline data, block address replacement, size recovery, and stale previous-index cleanup.
- `f2fs_recover_fsync_data()` is the top-level recovery entry point.
- Cache lifecycle is provided by `f2fs_create_recovery_cache()` and `f2fs_destroy_recovery_cache()`.

## Control flow

Recovery starts by taking `cp_global_sem` to prevent checkpointing. The first pass starts at the warm-node current segment next-free block and follows `next_blkaddr_of_node()` while blocks are valid and `is_recoverable_dnode()` matches the checkpoint version/CRC. It records fsync-marked nodes, may recover missing inode pages for inode+dentry-mark nodes, and uses cycle detection to reject looped node chains.

In non-check-only mode, the second pass walks the same node chain. For each fsynced inode entry, inode nodes update VFS/F2FS inode metadata, the last dentry-marked inode node restores the directory entry, and every matching dnode calls `do_recover_data()`. Data recovery first restores inline xattrs or xattr nodes, then inline data, then walks block addresses in the recovered node and reconciles source and destination block mappings using reservation, truncation, previous-node index cleanup, and `f2fs_replace_block()`.

After data recovery, F2FS allocates new segments, truncates temporary meta pages, checks and fixes zoned-device write pointers, clears `SBI_POR_DOING` on success, drops temporary inode lists, and writes a recovery checkpoint when actual recovery occurred.

## Dependencies

This file depends on F2FS core structures and helpers, node footer helpers from `node.h`, segment/current-summary logic from `segment.h`, quota APIs, directory entry helpers, dnode traversal and recovery helpers from `node.c`, checkpoint locking and checkpoint writing, zoned-device write pointer repair, and Linux unaligned access for saved encrypted+casefolded filename hashes.

## Integration points

`node.c` provides `is_recoverable_dnode()`, node folio reads, node info, dnode traversal, xattr/inode-page recovery, and block replacement. `namei.c` and directory code create the fsync/dentry marks and parent/name metadata that this file later consumes. Checkpoint code calls `f2fs_recover_fsync_data()` during mount or recovery probing. Quota and project quota code is integrated when recovered inode ownership changes.

## Risks

- Recovery correctness depends on fsync and dentry marks written by node writeback; missing marks can lose dentries or inode metadata.
- `check_index_in_prev_nodes()` must remove stale references to a block before replacement to avoid two logical offsets owning one block.
- Filename recovery for encrypted and casefolded directories relies on saved hash data in the raw inode name area.
- Error handling intentionally leaves recovery lists with `drop` semantics so unrecovered inodes are marked synced/dropped; incorrect drop decisions can lose recoverable data.
- Cycle detection protects against corrupted next-block chains; disabling it risks infinite recovery scans.
- The local source snapshot shows apparent syntax anomalies: a duplicated `} else {` in `recover_dentry()`, an extra `}` before summary-folio lookup in `check_index_in_prev_nodes()`, and therefore likely compile failures unless this subset is preprocessed or patched elsewhere.

## Test/build signals

Tests should cover mount-time `check_only` and full recovery modes, fsync of new files and renamed files, encrypted and casefolded filename recovery, inline data and inline xattr recovery, xattr-node recovery, quota owner/project changes, stale-block cleanup, zoned-device write pointer repair, and corrupted node-chain detection. Useful signals include `f2fs_notice()` recovery summaries, `SBI_IS_RECOVERED`, recovery checkpoint reason `CP_RECOVERY`, and fsck-required flags on corruption paths.
