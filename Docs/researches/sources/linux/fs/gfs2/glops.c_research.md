# Research: sources/linux/fs/gfs2/glops.c

## Purpose

`glops.c` implements type-specific glock operations for GFS2. The generic state machine in `glock.c` decides when a glock should promote, demote, sync, invalidate, instantiate, or handle callbacks; this file defines what those actions mean for inode, resource group, freeze, iopen, flock, metadata, quota, and journal glocks.

It also provides helpers for flushing a glock's active item list and syncing inode metadata.

## Important APIs/Data Structures

- `gfs2_freeze_wq`: global workqueue for freeze handling.
- AIL helpers:
  - `gfs2_ail_flush()` is exported through `glops.h` and flushes glock-associated AIL buffers with revokes and a log flush.
  - `__gfs2_ail_flush()` does the locked reverse walk over `gl->gl_ail_list`.
  - `gfs2_ail_empty_gl()` ensures all AIL buffers and revokes for a glock are flushed.
- Resource group callbacks:
  - `rgrp_go_sync()` flushes log state, writes resource group metadata, empties the AIL, and frees clone bitmaps when an exclusive rgrp glock is demoted/unlocked.
  - `rgrp_go_inval()` releases resource group buffers and truncates the relevant metadata page range.
  - `gfs2_rgrp_go_dump()` dumps resource group state through the glock debug path.
- Inode callbacks:
  - `gfs2_inode_metasync()` writes and waits on the inode glock's metadata mapping.
  - `inode_go_sync()` waits for regular-file direct I/O, flushes metadata and data, empties the AIL, clears dirty state, and wakes pending glop waiters.
  - `inode_go_inval()` truncates metadata and/or data cache, marks instantiate-needed, invalidates ACL/security/dir hash caches, and handles rindex invalidation.
  - `gfs2_dinode_in()` imports an on-disk dinode into `struct gfs2_inode` and the embedded VFS inode.
  - `inode_go_instantiate()` refreshes the inode from disk when needed.
  - `inode_go_held()` waits for direct I/O and resumes interrupted truncate work for exclusive holders.
  - `inode_go_dump()` adds inode details to glock debug output.
- Freeze and iopen callbacks:
  - `freeze_go_callback()` reacts to remote freeze demotion by scheduling freeze work.
  - `freeze_go_xmote_bh()` refreshes journal head/log pointers after freeze glock state changes.
  - `iopen_go_callback()` queues eviction attempts when a remote node wants an iopen glock unlocked.
- Operation tables: `gfs2_inode_glops`, `gfs2_rgrp_glops`, `gfs2_freeze_glops`, `gfs2_iopen_glops`, `gfs2_flock_glops`, `gfs2_nondisk_glops`, `gfs2_quota_glops`, `gfs2_journal_glops`, `gfs2_meta_glops`, and `gfs2_glops_list[]`.

## Control Flow

The main control flow is callback-driven:

1. A glock is created with one operation table.
2. During demotion or unlock, `glock.c` calls `go_sync()` before the DLM conversion and `go_inval()` when cache must be discarded.
3. When a glock becomes held, `glock.c` calls `go_instantiate()` if `GLF_INSTANTIATE_NEEDED` is set, then `go_held()` if provided.
4. Remote demote requests call `go_callback()`.
5. Debug dumps call `go_dump()` for type-specific attached-object details.

For inode glocks, sync flow is particularly important: regular files may unmap shared mappings and wait for DIO, dirty glocks trigger a log flush, data and metadata mappings are written and waited on, AIL entries are emptied, and dirty flags are cleared after writeback can no longer re-mark them unexpectedly.

For resource group glocks, sync requires an exclusive state, a log flush, metadata writeback for the resource group block range, AIL emptying, and clone bitmap cleanup.

## Dependencies

This file includes `gfs2.h`, `incore.h`, `bmap.h`, `glock.h`, `glops.h`, `inode.h`, `log.h`, `meta_io.h`, `recovery.h`, `rgrp.h`, `util.h`, `trans.h`, `dir.h`, and `lops.h`, plus Linux buffer/bio/security/ACL headers.

Within the listed subset, its strongest dependencies are:

- `incore.h` for `struct gfs2_glock`, `struct gfs2_inode`, `struct gfs2_rgrpd`, `struct gfs2_sbd`, flags, and callback table shape.
- `glock.h` for state constants, DIO invalidation flags, assertions, and glock helpers.
- `inode.h` for `gfs2_is_stuffed()`, `gfs2_set_inode_blocks()`, `gfs2_set_aops()`, and inline inode predicates.
- `glops.h` for its exported declarations.

## Integration Points

- `glock.c` invokes these callbacks as part of glock state transitions.
- `inode.c` creates inode and iopen glocks with `gfs2_inode_glops` and `gfs2_iopen_glops`; `inode_go_instantiate()` completes the disk refresh for lookup paths.
- `file.c` calls `gfs2_ail_flush()` during fsync and relies on inode glock sync/invalidation for mmap and writeback correctness.
- `incore.h` exposes `gl_object`; this file attaches behavior to that pointer by interpreting it as an inode or resource group.

## Risks

- AIL flushing assumes buffers are not dirty, locked, or pinned outside fsync-tolerated cases. Violations withdraw the filesystem.
- `inode_go_inval()` and `rgrp_go_inval()` must only discard cache after dirty data has been made safe or after withdrawal; otherwise data/metadata can be lost.
- `gfs2_dinode_in()` validates disk fields such as inode number, type, height, directory depth, exhash consistency, and stuffed size. Relaxing these checks risks accepting corrupt metadata.
- Freeze and iopen callbacks run in cluster-sensitive paths where reference handling and workqueue scheduling must avoid races with unmount and eviction.
- Operation table flags such as `GLOF_ASPACE` and `GLOF_LVB` must match callback expectations. Inode glocks require both metadata address space and LVB support.

## Test/Build Signals

- Build success verifies callback signatures and operation table declarations match `incore.h` and `glops.h`.
- Runtime signals include clean glock demotion, successful fsync, clean unmount, correct inode refresh after remote invalidation, successful resource group allocation/free cycles, and no unexpected filesystem withdrawal from AIL errors.
- Debugfs glock dumps should include inode or resource-group details when `go_dump` is active.
