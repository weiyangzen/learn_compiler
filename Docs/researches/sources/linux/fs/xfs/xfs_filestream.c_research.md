# Research: sources/linux/fs/xfs/xfs_filestream.c

## Purpose
This file implements filestream allocation-group selection. Filestreams associate a directory, usually the parent of a file being allocated, with an AG so related file data tends to be placed together while avoiding AG contention where possible.

## Important APIs and Data Structures
- `struct xfs_fstrm_item` stores an MRU cache element and a referenced `struct xfs_perag`.
- `enum xfs_fstrm_alloc` carries internal selection flags for userdata and low-space behavior.
- `xfs_filestream_select_ag` is the allocation entry point.
- `xfs_filestream_mount` and `xfs_filestream_unmount` create and destroy the mount MRU cache.
- `xfs_filestream_deassociate` removes an inode's cached association.

## Control Flow
Selection first tries to identify the parent directory through dentry aliases. It looks up an MRU association by parent inode, takes an active perag reference, adjusts allocation hints, and verifies the cached AG still has a long enough free extent unless the transaction is in low-space mode. If no usable association exists, it removes any old association, chooses a starting AG from the old AG, inode32 rotor, or parent inode AG, and scans AGs.

The AG scan tracks the AG with the most free blocks while preferring an AG with no existing filestream users, sufficient longest free extent or minimum free blocks, and suitable metadata/data preference. It retries once for AGF lock contention, then relaxes into low-space mode, and finally falls back to the freest or first AG. A successful new association increments filestream and active references and inserts an MRU cache item.

## Dependencies
The file depends on XFS allocation arguments, bmap free-space probing, MRU cache, perag lifetime and counters, AG reservations/preferences, transaction low-space flags, dentry parent discovery, mount tunables, and tracepoints.

## Integration Points
Block allocation code calls `xfs_filestream_select_ag` when a file or mount has filestream policy enabled. Mount setup and teardown manage `mp->m_filestream`. Inode teardown or policy changes can call `xfs_filestream_deassociate`.

## Risks
Reference accounting on `pagf_fstrms` and active perag references is subtle because cached associations and current allocations hold different references. Low-space fallback intentionally permits sharing an AG, which can reduce locality. Parent discovery through dentries can fail, causing fallback to inode zero associations. AGF lock contention can skip AGs on the first pass.

## Test and Build Signals
Tests should cover MRU reuse, association expiration, low-space fallback, metadata-preferred AG avoidance for userdata, inode32 rotor behavior, parentless files, and mount/unmount cleanup. The visible source has a duplicated `struct xfs_bmalloca *ap` parameter in `xfs_filestream_create_association`, which is a compile-time build signal.
