# Research: sources/linux/fs/ubifs/orphan.c

## Purpose

`orphan.c` manages UBIFS orphan inode tracking. An orphan is an inode whose committed inode node has link count zero, commonly from an unlinked but still-open file. UBIFS records orphan inode numbers in a fixed orphan area so that after an unclean unmount it can delete those inodes without scanning the entire index.

## Important APIs/Data Structures

- `ubifs_add_orphan()` inserts a new orphan into the RB-tree and new-orphan list.
- `ubifs_delete_orphan()` removes or defers removal of an orphan when the inode is actually deleted.
- `ubifs_orphan_start_commit()` freezes new orphans for the current commit.
- `ubifs_orphan_end_commit()` writes committed orphans and erases delayed deletes.
- `ubifs_clear_orphans()` unmaps the orphan area on clean writable mount.
- `ubifs_mount_orphans()` sets `max_orphans`, allocates the orphan buffer for writable mounts, and either kills old orphans after unclean mount or clears stale records after clean mount.
- `kill_orphans()` and `do_kill_orphans()` scan orphan nodes and remove corresponding inodes from the TNC.

Primary data structures are `struct ubifs_orphan`, `struct ubifs_orph_node`, `c->orph_tree`, `c->orph_list`, `c->orph_new`, `c->orph_cnext`, `c->orph_dnext`, and orphan area head fields `ohead_lnum/ohead_offs`.

## Control Flow

At runtime, `ubifs_add_orphan()` allocates an orphan, enforces `c->max_orphans`, inserts by inode number into `c->orph_tree`, and links it into both the all-orphans list and new list. `ubifs_delete_orphan()` looks up the inode; if it is currently being committed, deletion is deferred with `del` and `dnext`, otherwise the entry is removed immediately.

During commit start, `ubifs_orphan_start_commit()` moves all entries from `orph_new` to the commit chain, clears their `new` flag, sets `cmt`, records `cmt_orphans`, and updates `no_orphs`. Commit end writes the chain if nonempty. If the current orphan-area tail lacks enough capacity, `commit_orphans()` consolidates all non-new orphans starting from `orph_first` and writes atomically. The last orphan node in a commit has the high bit of `cmt_no` set, which mount recovery uses to detect out-of-date orphan LEBs.

At mount, `ubifs_mount_orphans()` either calls `kill_orphans()` for unclean mounts or clears the area for clean writable mounts. `kill_orphans()` scans orphan LEBs in order, recovers a LEB if scanning reports `-EUCLEAN`, and `do_kill_orphans()` removes each inode through `ubifs_tnc_remove_ino()` only if the indexed inode still has `nlink == 0`, preserving reborn temporary-file cases.

## Dependencies

This file includes `ubifs.h`. It depends on RB-tree/list primitives, `orphan_lock`, UBIFS scanner and recovery (`ubifs_scan`, `ubifs_recover_leb`), TNC lookup/removal, node dumping, LEB unmap/write/change helpers, endian conversion, and debug index-walk helpers.

## Integration Points

The master node's `UBIFS_MST_NO_ORPHS` flag influences mount-time orphan scanning. Replay and recovery update the TNC before orphan cleanup can be committed. Commit sequencing calls orphan start/end around other commit stages. `recovery.c` notes that orphan deletion and GC recovery order matters for later mounts. Xattr limits in `misc.h` are tied to `c->max_orphans`.

## Risks

The orphan area is fixed-size; correctness depends on `max_orphans` matching half-area capacity and consolidation preserving all non-new orphans. Deleting committed orphans is delayed to avoid losing records during an in-progress commit, so list and RB-tree state must remain consistent under `orphan_lock`. Mount recovery must distinguish out-of-date orphan nodes from current ones using commit numbers and the last-node flag. Removing an inode that has been relinked would be data loss; the code checks `nlink == 0` before TNC removal.

## Test/Build Signals

Useful tests include unlink-open-close workloads across commits, power cuts after orphan node writes, consolidation with a nearly full orphan area, clean and unclean mounts, read-only mounts, and O_TMPFILE/linkat rebirth cases. Debug signal comes from `dbg_check_orphans()`, which scans orphan records and walks the index to detect missing orphan records for zero-link inodes.
