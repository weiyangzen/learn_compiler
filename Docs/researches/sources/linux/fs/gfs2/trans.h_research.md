# Research: sources/linux/fs/gfs2/trans.h

## Purpose
`trans.h` declares GFS2 transaction APIs and block reservation constants for common metadata operations. It gives filesystem code a shared vocabulary for how many log blocks to reserve before changing dinodes, rgrp headers, bitmaps, xattrs, quotas, statfs, and journaled data.

## Important APIs/data structures
Constants include `RES_DINODE`, `RES_INDIRECT`, `RES_JDATA`, `RES_DATA`, `RES_LEAF`, `RES_RG_HDR`, `RES_RG_BIT`, `RES_EATTR`, `RES_STATFS`, and `RES_QUOTA`. The inline `gfs2_rg_blocks` calculates rgrp bitmap/header blocks needed for an allocation based on requested blocks and the inode reservation's rgrp. Function prototypes mirror `trans.c`.

## Control flow
Callers estimate metadata and revoke needs, call `gfs2_trans_begin`, mark each changed buffer with `gfs2_trans_add_meta` or `gfs2_trans_add_data`, add or remove revokes if freeing/reusing blocks, then call `gfs2_trans_end`.

## Dependencies
The header depends on GFS2 inode, transaction, superblock, rgrp, glock, buffer-head, and folio types. `gfs2_rg_blocks` assumes `ip->i_res.rs_rgd` is populated before allocation transactions.

## Integration points
The constants are used throughout allocation, xattr, statfs, quota, inode, and directory code to size journal reservations. The data-buffer helper integrates with folio-based write paths, while revoke helpers integrate with deallocation and block reuse.

## Risks
Under-reserving blocks or revokes can force withdraws or log accounting failures. Over-reserving reduces concurrency and available log capacity. `gfs2_rg_blocks` returns `0` for non-positive requests and otherwise adds `rd_length`, so callers must pass realistic allocation sizes.

## Test/build signals
Build tests catch prototype drift. Runtime signals include transaction assertions staying quiet under xattr, allocation, truncate, quota, and statfs workloads, especially when block allocations span rgrp bitmap updates.
