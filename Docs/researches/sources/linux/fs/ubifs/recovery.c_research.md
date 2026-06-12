# Research: sources/linux/fs/ubifs/recovery.c

## Purpose

`recovery.c` implements UBIFS recovery from unclean unmounts. It repairs master-node corruption, scans and cleans corrupted LEB tails caused by interrupted writes, recovers log LEBs and journal/index/LPT heads, defers writeback during read-only mounts, recovers a usable GC LEB, and fixes inode size inconsistencies discovered during journal replay.

The file's policy is conservative: recover corruption patterns consistent with power cuts, but reject corruption that implies unrelated media or filesystem damage.

## Important APIs/Data Structures

- Master recovery: `ubifs_recover_master_node()` and `ubifs_write_rcvrd_mst_node()`.
- LEB recovery: `ubifs_recover_leb()`, `ubifs_recover_log_leb()`, `ubifs_recover_inl_heads()`, and `ubifs_clean_lebs()`.
- GC recovery: `ubifs_rcvry_gc_commit()`.
- Size recovery: `ubifs_recover_size_accum()`, `ubifs_recover_size()`, and `ubifs_destroy_size_tree()`.
- Helpers include `is_empty()`, `first_non_ff()`, `get_master_node()`, `fix_unclean_leb()`, `drop_last_group()`, `drop_last_node()`, `recover_head()`, and `clean_an_unclean_leb()`.

Important local structures are `struct ubifs_unclean_leb` entries in `c->unclean_leb_list` and `struct size_entry` nodes in `c->size_tree`.

## Control Flow

Master recovery reads both master LEBs with `get_master_node()`, which accepts at most one plausible corruption area followed by empty space. `ubifs_recover_master_node()` chooses the latest valid mirror by offset and corruption state, copies it into `c->mst_node`, and either writes a recovery-marked master node immediately or, for read-only mount, saves a copy in `c->rcvrd_mst_node` and forces the in-memory master node dirty so remount-to-RW will finish recovery.

`ubifs_recover_leb()` scans from a starting offset. Valid nodes are accumulated; padding is skipped; empty space, garbage, bad padding, or corrupt nodes trigger power-cut checks. The function verifies corruption is in the last write area or that no more nodes follow a corrupt node. It may drop an incomplete grouped tail, drop the last GC node, and then either queues the LEB for later cleaning on read-only mount or rewrites/unmaps it immediately through `fix_unclean_leb()`.

`ubifs_recover_log_leb()` only permits recovery at the end of the log, checking the next log LEB against the commit-start sequence number. `ubifs_recover_inl_heads()` cleans possible half-written index and LPT heads. `ubifs_clean_lebs()` later replays queued read-only cleanups.

`ubifs_rcvry_gc_commit()` finds or creates an empty LEB for `c->gc_lnum`, sometimes running a commit first and then garbage-collecting a dirty LEB through the GC head. Size recovery accumulates inode/data/truncation observations during replay into an RB-tree, removes data for missing inodes, and either fixes inode sizes in place or writes corrected inode nodes through the journal.

## Dependencies

This file includes `<linux/crc32.h>`, `<linux/slab.h>`, and `ubifs.h`. It depends on scanning and node validation (`ubifs_scan_a_node`, `ubifs_add_snod`), LEB I/O, master-node HMAC preparation, commit, lprops search/update, garbage collection, TNC lookup/removal/location, inode loading, journal inode writing, and UBIFS debug/dump functions.

## Integration Points

`master.c` invokes master recovery when mirrored master scanning reports `-EUCLEAN`. `replay.c` invokes LEB and log recovery while scanning buds/logs and calls `ubifs_recover_size_accum()` for replay entries when recovery is needed. `orphan.c` uses `ubifs_recover_leb()` while scanning the orphan area. The commit path is used by GC recovery to persist TNC updates produced by orphan and size recovery.

## Risks

The central risk is accepting too much corruption. The recovery model assumes sequential writes to erased space and only one interrupted write region; relaxing those checks can hide real corruption. Read-only recovery defers writes, so queued `unclean_leb_list` entries and `rcvrd_mst_node` must survive until remount-to-RW. GC recovery order is delicate because committing before/after GC changes what later mounts replay. Size recovery can remove orphaned data or enlarge inodes, so it must distinguish missing inode nodes from replay ordering effects.

## Test/Build Signals

Signals include power-cut tests at master write, log tail write, bud write, grouped journal node write, GC head write, and remount read-only then read-write. Size recovery needs truncation/write crash tests and missing-inode data-node tests. Authentication/HMAC master recovery should also be built and exercised. Debug output from recovery paths and clean remount after recovery are the strongest runtime signals.
