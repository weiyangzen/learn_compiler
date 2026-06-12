# Research: sources/linux/fs/xfs/scrub/agheader_repair.c

## Purpose
This file repairs XFS AG header metadata: secondary superblocks, AGF, AGFL, and AGI including unlinked inode buckets. It reconstructs headers from trusted mounted geometry, reverse mappings, btree roots, and live inode state.

## Important APIs and Data Structures
- `xrep_superblock`, `xrep_agf`, `xrep_agfl`, and `xrep_agi` are the public repair entry points.
- `struct xrep_agf_allocbt` accumulates free block and longest extent data from allocation btrees.
- `struct xrep_agfl` and `struct xrep_agfl_fill` use AG block bitmaps to infer and rewrite AGFL entries.
- `struct xrep_agi` stores discovered inode btree roots, staged iunlink bucket heads, inode bitmaps, and `xfarray` next/prev update records.
- `xrep_find_ag_btree_roots`, `xrep_reap_agblocks`, `xagino_bitmap`, `xagb_bitmap`, and `xfarray` are central repair helpers.

## Control Flow
Superblock repair refuses AG 0, reads the secondary superblock buffer, copies the mounted primary superblock, clears secondary-irrelevant repair/log-incompat bits, and logs the buffer. AGF repair requires rmapbt, force-reads AGF and AGFL, validates AGFL entries enough to exclude stale OWN_AG blocks, discovers allocation/rmap/refcount roots from rmap data, rewrites the AGF header, recalculates counters from the rebuilt btrees, logs the buffer, and refreshes per-AG state. AGFL repair gathers OWN_AG blocks from rmaps, subtracts btree metadata and crosslinked blocks, writes a fresh AGFL array, updates AGF counters, and frees excess blocks later. AGI repair discovers inobt/finobt roots, rebuilds unlinked inode chains from on-disk buckets, incore cache, and inobt scans, rewrites the AGI, commits staged iunlink pointer changes, and updates per-AG counters.

## Dependencies
Repair depends on reverse mapping btrees for reconstruction, allocation/inode/refcount btree cursors for validation, scrub reap helpers for retiring old metadata, and xfile-backed arrays for staged iunlink updates. It also uses buffer logging and transaction rolling to keep on-disk and in-core state synchronized.

## Integration Points
The scrub repair dispatcher calls these routines after `agheader.c` reports corruption. AGF/AGFL/AGI repair updates `sc->sa` buffers and per-AG opstate bits so later scrub and allocation paths see fresh counters. Iunlink repair integrates with inode cache lookup and inode logging through `xfs_iunlink_*` APIs.

## Risks
AG header repair has chicken-and-egg dependencies: AGF and AGFL repair use rmapbt and partially trusted header buffers to rediscover metadata. Missing rmapbt support returns `-EOPNOTSUPP`. Iunlink reconstruction must avoid losing unlinked inodes while handling stale on-disk chains, uncached inodes, and RCU inode-cache races.

## Test and Build Signals
Relevant build signals include rmapbt, reflink, finobt, inobtcounts, and online repair configuration. Runtime verification should include secondary superblock repair, AGF counter repair, AGFL duplicate/crosslink cases, and AGI unlinked-list recovery across cached and uncached inodes.
