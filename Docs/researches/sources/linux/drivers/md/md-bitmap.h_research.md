# Research: sources/linux/drivers/md/md-bitmap.h

## Purpose

`md-bitmap.h` defines the shared bitmap ABI used by MD bitmap backends and the rest of the MD driver. It describes the persistent bitmap superblock format, exported bitmap state bits, statistics structure, operation table, and inline wrappers that callers use without knowing which bitmap backend is active.

## Important APIs/Data Structures

- `BITMAP_MAGIC` and bitmap major versions define accepted on-disk formats: legacy host-endian version 3, default little-endian version 4, clustered version 5, and lockless version 6.
- `enum bitmap_state` defines bitmap flags and superblock state bits: stale, write error, llbitmap first-use, clean/assume-clean, daemon busy, and host-endian.
- `bitmap_super_t` is the 256-byte little-endian persistent superblock with magic, version, UUID, event counters, sync size, state, chunksize, daemon sleep, write-behind, reserved sectors, cluster node count, and cluster name.
- `struct md_bitmap_stats` exposes backend-neutral stats used by cluster and status paths.
- `typedef void (md_bitmap_fn)(...)` standardizes range callbacks for write/discard.
- `struct bitmap_operations` is the central backend contract for create/load/destroy, flush, dirty tracking, write-behind, resync decisions, metadata update, stats, cluster slot access, and sysfs groups.
- Inline helpers `md_bitmap_registered()`, `md_bitmap_enabled()`, `md_bitmap_start_sync()`, and `md_bitmap_end_sync()` hide null-backend fallback behavior.

## Control Flow

MD code checks `md_bitmap_registered()` and `md_bitmap_enabled()` before invoking backend-specific behavior. If no enabled bitmap exists, `md_bitmap_start_sync()` returns `true` for a default 1024-sector region, forcing normal resync, and `md_bitmap_end_sync()` simply returns a 1024-sector block size. When a backend is present, these helpers dispatch into `mddev->bitmap_ops`.

Backend lifecycle is represented by `create`, `load`, `destroy`, `resize`, `flush`, `write_all`, and `daemon_work`. I/O paths use `start_write`/`end_write` and discard equivalents. Recovery paths use `skip_sync_blocks`, `blocks_synced`, `start_sync`, `end_sync`, `cond_end_sync`, and `close_sync`. Cluster paths use `sync_with_cluster`, `get_from_slot`, `copy_from_slot`, `set_pages`, and `free`.

## Dependencies

The header depends on MD core declarations through `struct mddev`, `struct md_submodule_head`, and sector types. The actual implementations are conditionally compiled behind `CONFIG_MD_BITMAP` and `CONFIG_MD_LLBITMAP`, with no-op init/exit stubs when those options are disabled.

## Integration Points

- `md-bitmap.c` and `md-llbitmap.c` both populate `struct bitmap_operations` and register as MD bitmap submodules.
- `md-cluster.c` consumes bitmap stats and cluster-specific bitmap operations for slot recovery, resizing, and cross-node synchronization.
- MD core and RAID personalities call inline wrappers and operation-table members to coordinate dirty tracking with writes, discards, resync, recovery, and metadata updates.
- The superblock layout is shared persistent state between kernel assembly, recovery, clustered operation, and userspace tools that create or inspect MD bitmaps.

## Risks

- The superblock is fixed-size and endian-sensitive; changing fields or versions without compatibility handling can break assembly of existing arrays.
- `events` and `events_cleared` semantics determine when stale data requires full recovery, so backends must update them consistently.
- The operation table mixes mandatory and backend-specific callbacks; callers must guard callbacks that are not implemented by all backends.
- Inline fallback behavior forces resync when no bitmap is active, which is safe but can hide missing backend registration in tests unless stats/sysfs are checked.
- Cluster-only callbacks assume backend support from the classic bitmap implementation; using them against another backend requires explicit implementation.

## Test/Build Signals

- Builds should cover `CONFIG_MD_BITMAP=y/n` and `CONFIG_MD_LLBITMAP=y/n` to validate init/exit stubs and real declarations.
- ABI-sensitive tests should verify `sizeof(bitmap_super_t) == 256`, accepted version handling, UUID/event validation, and state bit persistence.
- Integration tests should validate that no-bitmap fallback forces full resync while active bitmap backends can skip clean regions.
