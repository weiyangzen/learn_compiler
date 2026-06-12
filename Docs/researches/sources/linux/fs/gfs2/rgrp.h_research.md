# Research: sources/linux/fs/gfs2/rgrp.h

## Purpose
`rgrp.h` declares the GFS2 resource group allocator interface used outside `rgrp.c`. It exposes rgrp lookup, rindex refresh, allocation reservation, block allocation/free, block type validation, rgrp list locking support, discard helpers, and small inline predicates.

## Important APIs/data structures
The header defines reservation sizing constants `RGRP_RSRV_MINBLKS` and `RGRP_RSRV_ADDBLKS`, allocation flag `GFS2_AF_ORLOV`, and `struct gfs2_rgrp_list`, which stores a dynamically sized array of `struct gfs2_rgrpd *` plus matching glock holders. Important prototypes include `gfs2_blk2rgrpd`, `gfs2_rindex_update`, `gfs2_inplace_reserve`, `gfs2_alloc_blocks`, `gfs2_free_meta`, `gfs2_unlink_di`, `gfs2_free_di`, `gfs2_check_blk_type`, `gfs2_rgrp_send_discards`, and `gfs2_fitrim`.

## Control flow
Callers typically refresh the rindex, locate a resource group with `gfs2_blk2rgrpd`, reserve blocks with `gfs2_inplace_reserve`, perform changes within a transaction, and release reservations with `gfs2_inplace_release`. Multi-rgrp callers build a `gfs2_rgrp_list` by adding block addresses, allocate holder records, acquire the glocks externally, and free the list when finished.

## Dependencies
The declarations depend on GFS2 core types from `incore.h` and kernel VFS types such as `struct inode`, `struct file`, `struct seq_file`, and `struct buffer_head`. Inline helpers assume `struct gfs2_blkreserv` has an rbtree node and that `struct gfs2_rgrpd` exposes `rd_data0` and `rd_data`.

## Integration points
This header is included by allocation users such as xattr, inode, bmap, super, utility, and tracing code. `rgrp_contains_block` is a common guard before converting filesystem block numbers to bitmap positions. The exported FITRIM and discard prototypes connect rgrp bitmap scanning with VFS ioctl support.

## Risks
The inline `gfs2_rs_active` uses `RB_EMPTY_NODE`, so callers must initialize reservation nodes before use. `rgrp_contains_block` only checks the represented data range, not rgrp padding, which matters because `gfs2_blk2rgrpd` has an `exact` mode for that distinction. The header intentionally hides `struct gfs2_rbm`, so external users must not bypass rgrp.c accounting.

## Test/build signals
Compile signals are mostly cross-file: any prototype drift between this header and `rgrp.c` users will break GFS2 builds. Runtime coverage should include allocations, frees, xattr deallocation, FITRIM, and block type checks because those are the main consumers of the declared API.
