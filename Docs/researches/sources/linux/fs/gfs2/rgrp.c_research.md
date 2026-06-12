# Research: sources/linux/fs/gfs2/rgrp.c

## Purpose
`rgrp.c` implements GFS2 resource group discovery, bitmap interpretation, block reservation, allocation, free, discard, and rgrp consistency handling. It is the allocator core for turning filesystem-relative block numbers into resource group bitmap positions and for keeping `rd_free`, `rd_dinodes`, reservations, statfs, quota, and rgrp LVB state consistent.

## Important APIs/data structures
The local `struct gfs2_rbm` is the key cursor: it combines a `struct gfs2_rgrpd *`, bitmap index, and bitmap-relative offset. `struct gfs2_extent` stores candidate free extents. Public entry points include `gfs2_rindex_update`, `gfs2_rgrp_go_instantiate`, `gfs2_inplace_reserve`, `gfs2_inplace_release`, `gfs2_alloc_blocks`, `__gfs2_free_blocks`, `gfs2_free_meta`, `gfs2_unlink_di`, `gfs2_free_di`, `gfs2_check_blk_type`, `gfs2_rlist_add`, `gfs2_fitrim`, and local lock wrappers. Reservation state is managed in each `struct gfs2_rgrpd` through `rd_rstree`, `rd_requested`, `rd_reserved`, `rd_free_clone`, and inode `struct gfs2_blkreserv`.

## Control flow
Rindex loading starts in `gfs2_rindex_update`, which locks the rindex inode as needed and calls `gfs2_ri_update`; that repeatedly reads `struct gfs2_rindex` entries, allocates `gfs2_rgrpd` objects, computes bitmap layout, attaches rgrp glocks, and inserts them into the superblock rbtree. Rgrp instantiation reads header and bitmap blocks with `gfs2_meta_read`/`gfs2_meta_wait`, imports on-disk counters, validates or initializes the LVB, and sets bitmap full flags.

Allocation first calls `gfs2_inplace_reserve`: it chooses a starting rgrp from an active reservation, the inode goal, or Orlov-style directory spreading; avoids congested or non-preferred rgrps on early passes; may reclaim unlinked dinodes; creates a multi-block reservation with `rg_mblk_search`; and reserves available blocks under `rd_rsspin`. `gfs2_alloc_blocks` then searches free bitmap states with `gfs2_rbm_find`, flips bits with `gfs2_alloc_extent`, updates the dinode goal and rgrp header, adjusts the reservation, changes statfs/quota, and emits `trace_gfs2_block_alloc`. Free paths clone bitmap bytes before changing them, update rgrp headers and LVBs, wipe journal state for metadata, and change statfs/quota as appropriate.

## Dependencies
This file depends heavily on `incore.h` structures, glock operations, metadata I/O, logging and transactions, quota, statfs, directory deletion helpers, and tracepoints from `trace_gfs2.h`. It uses kernel rbtree, buffer-head, block discard, random, prefetch, spinlock, and mutex APIs. On-disk formats come from `<linux/gfs2_ondisk.h>`.

## Integration points
The allocator is called by inode, bmap, directory, xattr, quota, and superblock code whenever blocks or dinodes are allocated or released. `gfs2_rgrp_dump` integrates with debugfs/status reporting. `gfs2_fitrim` serves the FITRIM ioctl path. LVB handling integrates local rgrp state with cluster locking. The rgrp list helpers let multi-rgrp deallocation code lock all affected resource groups in a defined set.

## Risks
Bitmap state transitions are guarded by `valid_change`; invalid transitions withdraw the filesystem, so callers must hold the right glock/local mutex and use the correct old/new states. Reservations require careful accounting under `rd_rsspin`; mismatches between `rd_requested`, `rd_reserved`, and `rd_free_clone` lead to allocator failure or rgrp error marking. The clone bitmap avoids reallocating recently freed blocks; missing clone maintenance could corrupt allocations. The source snapshot contains duplicated text around `read_rindex_entry`, `gfs2_rbm_find`, and `gfs2_alloc_extent`, including a duplicate `int error;`, which is a direct compile-risk signal.

## Test/build signals
Build coverage should compile this file with `CONFIG_GFS2_FS` and catch the duplicated declaration/block syntax. Runtime signals include successful mount, rindex update, statfs, allocation-heavy file creation, unlink/reclaim, FITRIM, quota accounting, and tracepoint output for `gfs2_block_alloc` and `gfs2_rs`. Filesystem consistency tests should exercise invalid rgrp metadata, low-space allocation passes, and unlinked dinode recovery.
