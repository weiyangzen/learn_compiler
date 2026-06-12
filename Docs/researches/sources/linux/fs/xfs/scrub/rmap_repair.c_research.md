# Research: sources/linux/fs/xfs/scrub/rmap_repair.c

## Purpose
This file rebuilds a per-AG rmapbt by deriving reverse mappings from primary metadata and inode mappings. It is the most complex AG btree repairer because it must scan filesystem inodes while preserving a live, updated shadow rmap tree.

## Important APIs/Data Structures
Public entry points are `xrep_setup_ag_rmapbt` and `xrep_rmapbt`. `struct xrep_rmap` owns the staged new btree, mutex, in-memory `xfbtree`, live rmap hook, inode scan cursor, record counts, free-space btree block accounting, and old rmapbt counters. Helper structures accumulate inode fork mappings, inode btree regions, AGFL regions, and rmap gaps.

## Control Flow
Setup enables rmap filesystem gates, allocates xfbtree storage, and stores context in `sc->buf`. Repair initializes a memory rmapbt and live-update hook, records non-space metadata rmaps, drops AG locks and transaction resources, scans all inodes for relevant data and attr fork mappings, then relocks the AG. It validates and counts staged rmaps, reserves space for the new tree, iteratively computes `OWN_AG` rmaps for free-space metadata and the new rmapbt, bulk-loads a staged rmapbt, commits it to the AGF, updates AGF counters, and reaps old rmapbt blocks by comparing new rmap gaps to bnobt free space.

## Dependencies
The repair depends on inode scanning, bmap btree walking, AG metadata cursors, memory btrees, live rmap hooks, newbt staging, allocation repair helpers, and bitmap utilities. It interacts with realtime metadata btree inodes when scanning metadata btree forks.

## Integration Points
This repairer is invoked by AG rmap scrub setup and the repair operation table. It supplies the authoritative rmap reconstruction that refcount repair and other scrubbers rely on later.

## Risks
Dropped locks during full inode scan create staleness risk, mitigated by live-update hooks and iscan visit filtering. Any hook failure aborts the scan. Reservation iteration must avoid generating recursive rmap updates for blocks allocated to the new rmapbt.

## Test/Build Signals
Build requires online repair, xfbtree, iscan, and rmap hook support. Runtime signals include `-EFSCORRUPTED` on impossible mappings, aborted iscan state, successful AGF counter reset, and per-AG reservation reset requests.
