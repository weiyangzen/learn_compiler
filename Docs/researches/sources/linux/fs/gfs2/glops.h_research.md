# Research: sources/linux/fs/gfs2/glops.h

## Purpose

`glops.h` declares the per-glock-type operation tables and a small set of helper functions implemented in `glops.c`. These operation tables are how the generic glock state machine in `glock.c` delegates type-specific work such as syncing inode metadata, invalidating resource group buffers, handling freeze callbacks, and dumping attached objects.

## Important APIs/Data Structures

- `gfs2_freeze_wq`: workqueue used for cluster freeze handling.
- Operation tables:
  - `gfs2_meta_glops`
  - `gfs2_inode_glops`
  - `gfs2_rgrp_glops`
  - `gfs2_freeze_glops`
  - `gfs2_iopen_glops`
  - `gfs2_flock_glops`
  - `gfs2_nondisk_glops`
  - `gfs2_quota_glops`
  - `gfs2_journal_glops`
- `gfs2_glops_list[]`: indexed table from glock type constants to operation-table pointers.
- `gfs2_inode_metasync(struct gfs2_glock *gl)`: writes and waits on an inode glock's metadata address space.
- `gfs2_ail_flush(struct gfs2_glock *gl, bool fsync)`: removes buffers associated with a glock from the active item list by adding revokes and flushing the log.

The concrete callback shape comes from `struct gfs2_glock_operations` in `incore.h`.

## Control Flow

This header only declares symbols, but the intended flow is:

1. Callers acquire or create glocks with a selected `gfs2_glock_operations` table.
2. The generic glock code calls callbacks such as `go_sync`, `go_inval`, `go_instantiate`, `go_held`, `go_xmote_bh`, `go_dump`, or `go_callback` as lock state changes.
3. Higher-level code such as `file.c` may call exported helpers directly; for example `gfs2_fsync()` calls `gfs2_ail_flush()` after metadata sync.

## Dependencies

The header includes `incore.h` because it names `struct gfs2_glock` and `struct gfs2_glock_operations`. The declared symbols are implemented in `glops.c` and consumed by `glock.c`, `inode.c`, and `file.c`.

## Integration Points

- `glock.c`: stores the selected `gl_ops` pointer in each glock and invokes callbacks during promotion, demotion, instantiation, debug dumps, and remote demote notifications.
- `inode.c`: passes `gfs2_inode_glops` and `gfs2_iopen_glops` to `gfs2_glock_get()` during inode lookup and creation.
- `file.c`: uses `gfs2_ail_flush()` for fsync and references glock operation tables indirectly through inode glocks.
- `incore.h`: defines `GLOF_ASPACE` and `GLOF_LVB`, which operation tables use to request attached metadata mappings or lock value blocks.

## Risks

- The operation table declarations are global contracts. A mismatch between a glock type and the operation table passed to `gfs2_glock_get()` would corrupt locking semantics.
- Missing `go_sync` or `go_inval` callbacks on a type that owns dirty cache would allow demotion without proper writeback or invalidation.
- `gfs2_ail_flush()` is a journaling-sensitive helper; misuse outside fsync/demotion contexts can affect revoke ordering.

## Test/Build Signals

- Link-time success verifies that all extern operation tables and helper functions are defined exactly once in `glops.c`.
- Functional signals include successful inode lookup/refresh, resource group demotion, fsync, freeze coordination, iopen eviction, and flock acquisition.
- Debugfs glock dumps exercise `go_dump` callbacks declared through these operation tables.
