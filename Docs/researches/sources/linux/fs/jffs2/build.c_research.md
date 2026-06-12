# Research: sources/linux/fs/jffs2/build.c

## Purpose
This file builds JFFS2 in-memory filesystem state after mounting an MTD device. It allocates eraseblock metadata, scans flash nodes, reconstructs inode/link relationships from dirents, removes unlinked inode trees, initializes xattr/summary-related state, computes garbage-collection reservation thresholds, and prepares block lists for normal operation.

## Important APIs and Data Structures
The main entry point is `jffs2_do_mount_fs()`. Internal helpers include inode-cache iteration helpers (`first_inode_chain()`, `next_inode()`, `for_each_inode`), `jffs2_build_inode_pass1()`, `jffs2_build_filesystem()`, `jffs2_build_remove_unlinked_inode()`, and `jffs2_calc_trigger_levels()`. Important structures are `struct jffs2_sb_info`, `struct jffs2_eraseblock`, `struct jffs2_inode_cache`, `struct jffs2_full_dirent`, and `struct jffs2_raw_node_ref`.

## Control Flow
Mount setup initializes free space, computes block count, allocates the eraseblock array, initializes all block lists, initializes summary state, and calls `jffs2_build_filesystem()`. Filesystem build marks scanning, calls `jffs2_scan_medium()` to populate inode caches and scan dirents, then pass 1 walks directory scan dirents to increment child link counts and detect hard-linked directories. Pass 2 removes inode caches with zero link count, obsoletes their raw nodes, and cascades child link decrements through a dead-dirent list. A final pass frees temporary scan dirents and records directory parent inode numbers. It then builds the xattr subsystem, clears building flags, rotates block lists for wear leveling, and returns to mount setup for trigger-level calculation.

## Dependencies
The file depends on JFFS2 scanning, inode-cache lookup/freeing, raw-node obsoletion, full-dirent allocation/freeing, xattr subsystem initialization/cleanup, summary initialization/exit, eraseblock list management, MTD geometry fields, `jffs2_can_mark_obsolete()`, `jffs2_rotate_lists()`, vmalloc/kzalloc allocation, and scheduler rescheduling points.

## Integration Points
`jffs2_do_mount_fs()` is part of the JFFS2 mount path and prepares state consumed by read/write, garbage collection, erase, and xattr code. `background.c` later uses the reservation thresholds computed here to decide when the GC thread should run. Scan code provides the temporary inode and dirent structures, while erase code eventually frees inode caches whose nodes were marked obsolete during build.

## Risks
Mount correctness depends on accurately reconstructing link counts from potentially stale flash dirents. Missing child inode caches cause dirent nodes to be marked obsolete, and hard-linked directories are warned about after cleanup attempts. Unlinked directory removal is iterative to avoid recursion but can cascade through many children. Allocation failures or scan/xattr errors require careful cleanup of temporary dirents, xattr state, raw refs, and eraseblock arrays. Reservation thresholds are conservative; bad calculations can either reject writes too early or leave too little space for deletion and GC.

## Test and Build Signals
Build coverage requires core JFFS2 scan, erase, summary, xattr, and memory allocation helpers. Runtime signals include successful mount after full flash scan, consistent inode parent/link counts, obsolete marking for unreachable nodes, cleaned temporary `scan_dents`, initialized xattr subsystem, rotated block lists, and debug output showing calculated deletion/write/GC trigger levels. Failure paths should release summary state and eraseblock memory and report mount failure as `-ENOMEM` or `-EIO`.
