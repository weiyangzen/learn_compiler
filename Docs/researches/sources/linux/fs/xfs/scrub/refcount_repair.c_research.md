# Research: sources/linux/fs/xfs/scrub/refcount_repair.c

## Purpose
This file rebuilds a corrupt per-AG refcount btree from reverse mapping records. It derives shared extent and CoW staging refcount records, bulk-loads a replacement refcount btree, commits the new root to the AGF, and reaps old refcountbt blocks.

## Important APIs/Data Structures
The public repair entry points are `xrep_setup_ag_refcountbt` and `xrep_refcountbt`. `struct xrep_refc` stores the collected `xfarray` of `xfs_refcount_irec` records, new btree staging state, old refcountbt block bitmap, cursor position, and block counters. The repair relies on `rcbag` to model overlapping rmaps during sweep-line refcount reconstruction.

## Control Flow
Setup allocates an xfbtree backing store for the rmap record bag. Repair requires rmapbt support, allocates an `xfarray` large enough for one record per AG block, and scans the rmapbt. `xrep_refc_walk_rmaps` filters out unshareable mappings, records CoW staging extents, and records old refcountbt blocks. `xrep_refc_find_refcounts` sweeps sorted rmaps with an `rcbag`, stashing shared records whenever overlap depth changes above one. Records are sorted in ondisk order, validated for non-overlap, and then bulk-loaded into a staged refcountbt. The staged tree is committed to the AGF, AGF counters and perag state are reset, the transaction is rolled, and old btree blocks are reaped.

## Dependencies
The repair depends on healthy enough rmapbt, bnobt, and inobt cursors to derive and validate records. It uses `xrep_newbt`, `xfarray`, `xagb_bitmap`, `rcbag`, XFS refcount btree staging, and common repair transaction helpers.

## Integration Points
`xchk_setup_ag_refcountbt` calls the setup hook when repair is possible. `xrep_refcountbt` installs new AG metadata and sets reservation reset state through common repair helpers.

## Risks
The algorithm cannot operate without rmapbt. Any rmap corruption can become repair failure or incorrect reconstruction. Btree-height repair levels must be managed carefully to avoid verifier failures while old blocks are still in the AIL. Refcount overflow is clamped to `XFS_REFC_REFCOUNT_MAX`.

## Test/Build Signals
Build requires `CONFIG_XFS_ONLINE_REPAIR` and refcount/rmap staging support. Runtime success is a zero return followed by a re-scrub; failures include `-EOPNOTSUPP`, `-ENOMEM`, `-EFSCORRUPTED`, and allocation or transaction errors.
