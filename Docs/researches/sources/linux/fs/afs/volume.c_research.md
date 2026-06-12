# Research: sources/linux/fs/afs/volume.c

## Purpose
This file manages AFS volume records. It creates volume objects from VLDB records, inserts them into per-cell lookup trees, attaches them to server lists, refreshes stale volume/server metadata, activates optional fscache state, and destroys volumes when references drain.

## Important APIs/Data Structures
- `afs_create_volume(struct afs_fs_context *)` performs VLDB lookup and returns a usable `struct afs_volume`.
- `afs_try_get_volume()`, `afs_get_volume()`, and `afs_put_volume()` manage volume references and destruction.
- `afs_activate_volume()` and `afs_deactivate_volume()` manage optional fscache volume cookies.
- `afs_check_volume_status(struct afs_volume *, struct afs_operation *)` refreshes stale volume records.
- `struct afs_volume` stores volume IDs, type, name, cell pointer, server list pointer, locks, update time, open mmap list, callback locks, flags, and debug/reference state.

## Control Flow
Volume creation starts with `afs_vl_lookup_vldb()`, which runs a VL cursor over available VL servers and issues `afs_vl_get_entry_by_name_u()` until rotation stops. `afs_create_volume()` interprets VLDB flags, applies forced or preferred type selection, and calls `afs_lookup_volume()`. Allocation initializes the volume, copies all volume IDs and the selected name/type, allocates a server list from the VLDB record, and stores that list through RCU. Insertion into the cell's RB tree either publishes the new volume, returns an existing live record, or replaces a dying tree node.

Reference drops schedule `afs_destroy_volume()` via workqueue. Destruction detaches from servers, removes the record from the cell tree/proc list, drops the server list and cell references, traces, and frees with RCU. Status refresh uses the volume ID as a decimal VLDB query, updates the volume name if renamed, allocates a fresh server list, compares/annotates it against the old list, swaps it under `servers_lock` if changed, reattaches server relationships, and sets the next update interval shorter during RO replication.

`afs_check_volume_status()` serializes refresh with `AFS_VOLUME_UPDATING` and `AFS_VOLUME_WAIT`, allowing one updater while others wait on a bit. It retries boundedly after waits and marks the volume as needing update if refresh fails.

## Dependencies
The file depends on VL cursor and VL client code, AFS server-list allocation/attachment helpers, cell volume RB tree and proc hlist state, Linux RCU/RB tree/refcount/workqueue primitives, fscache when `CONFIG_AFS_FSCACHE` is enabled, and operation state for refresh keys and interruptibility.

## Integration Points
Mount and automount paths call `afs_create_volume()` to resolve AFS volume names. File operations call `afs_check_volume_status()` before server operations when metadata may be stale. Server-list management connects volume records to file-server selection code. FSCACHE activation ties volume lifetime to cache volume cookies.

## Risks
RB tree insertion handles races with existing/dying volumes; mistakes can leak records or publish duplicates. Refresh swaps RCU server-list pointers and then reattaches volume/server back-links, so ordering matters. Name update has a TODO about RCU strings and currently copies into the fixed name buffer under refresh flow. Wait-bit handling must wake all blocked operations even on errors. Volume type selection must honor forced mount semantics.

## Test/Build Signals
Build coverage comes from AFS core compilation, plus fscache-specific paths when configured. Runtime validation should include duplicate volume lookup races, VLDB no-volume cases, forced RW/RO/backup selections, renamed volume refresh, server-list changes, replication-shortened update intervals, reference teardown, and failed refresh preserving `AFS_VOLUME_NEEDS_UPDATE`.
