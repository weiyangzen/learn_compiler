# Research: sources/linux/fs/ubifs/master.c

## Purpose

`master.c` implements reading, validating, comparing, authenticating, and writing UBIFS master nodes. The master node is the mount-time root of UBIFS state: it records sequence and commit numbers, root index location/hash, log head, GC LEB, index head, LPT root/head/table/save locations, orphan flags, LEB count, and lprops summary totals. It is written to two master LEBs for recovery.

## Important APIs/Data Structures

- `ubifs_compare_master_node()` compares two master nodes while ignoring the common header and embedded HMAC, which are expected to differ between mirrored writes.
- `scan_for_master()` scans `UBIFS_MST_LNUM` and the next LEB, requires matching node count/offset/content, copies the latest valid master node, and verifies hash or HMAC when authentication is enabled.
- `validate_master()` checks all decoded fields for range, alignment, and summary consistency.
- `ubifs_read_master()` allocates `c->mst_node`, scans or recovers the master node, decodes little-endian fields into `struct ubifs_info`, handles volume auto-resize, and initializes old-index debug checking.
- `ubifs_write_master()` updates mutable fields and writes the master node twice with HMAC support.
- `mst_node_check_hash()` supports authenticated images whose superblock stores a hash of the master node body rather than a master-node HMAC.

The file centers on `struct ubifs_mst_node`, `struct ubifs_info`, `struct ubifs_zbranch` (`c->zroot`), and summary fields under `c->lst` and `c->bi`.

## Control Flow

Mount calls `ubifs_read_master()`. It allocates the aligned master-node buffer, calls `scan_for_master()`, and if scanning returns `-EUCLEAN`, delegates recovery to `ubifs_recover_master_node()`. After a readable master node exists, it clears the recovery flag in memory, decodes all master-node fields into `c`, copies the root-index hash, propagates the no-orphans flag, and adjusts accounting if the underlying volume grew since the last master write. `validate_master()` then rejects impossible sequence numbers, bad LEB ranges, bad alignment, oversized index/LPT references, invalid `lsave` placement for big LPT, and inconsistent free/dirty/used/dead/dark totals.

Writing starts from `UBIFS_MST_LNUM` at `c->mst_offs + c->mst_node_alsz`; if the next write does not fit, the LEB is unmapped and writing wraps to offset zero. The function updates `highest_inum`, copies the current root hash into the node, writes the first mirror with `ubifs_write_node_hmac()`, then writes the second mirror at the same offset, unmapping it first if needed.

## Dependencies

This file includes `ubifs.h`. It depends on the scanner (`ubifs_scan`, `ubifs_scan_destroy`), recovery (`ubifs_recover_master_node`), media writes/unmaps, authenticated hash/HMAC helpers, node dumping, endian conversion helpers, UBIFS layout constants, and debug old-index checking.

## Integration Points

`recovery.c` repairs master-node corruption and can write a recovered master node later after read-only mount. `lpt.c` and `lpt_commit.c` consume and update LPT locations and `hash_lpt` stored in the master node. `replay.c` uses decoded log head, index head, commit number, and max sequence number. `orphan.c` uses the no-orphans flag from the master node to skip orphan scanning when safe. The commit path must call `ubifs_write_master()` after index and LPT commit data are ready.

## Risks

Master-node validation is the gate between mount and arbitrary on-flash pointers. Missing a range or alignment check can let later code read or write outside the intended UBIFS area. Mirrored master nodes must match aside from header/HMAC; authentication code deliberately hashes only the body, so changes to the node layout must preserve those exclusions. Auto-resize adjusts free/dark counters in memory and in the node buffer, so mistakes can skew future budgeting. `ubifs_write_master()` assumes read-write media and no read-only error state.

## Test/Build Signals

Signals include mounting clean images, mounting after interrupted master-node writes, authenticated UBIFS mounts using both HMAC and zero-HMAC/hash modes, auto-resize tests where `leb_cnt` grows, and validation failures for crafted bad master fields. Build should cover `offsetof(struct ubifs_mst_node, hmac)`, hash lengths, and master-node alignment constants.
