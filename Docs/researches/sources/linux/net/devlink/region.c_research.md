# Research: sources/linux/net/devlink/region.c

## Purpose
`region.c` implements devlink address regions, snapshots, direct reads, snapshot id accounting, netlink region commands, and driver-facing region registration APIs. Regions let drivers expose binary diagnostic address spaces either at device scope or port scope.

## Important APIs/Data Structures
- `struct devlink_region` stores devlink or port ownership, region ops, snapshot list, `snapshot_lock`, maximum/current snapshot counts, and region size.
- `struct devlink_snapshot` stores snapshot id, region pointer, list node, and owned data buffer.
- Device regions live on `devlink->region_list`; port regions live on `devlink_port->region_list`.
- Snapshot ids are tracked in `devlink->snapshot_ids` xarray as reference counts encoded with xarray values.
- Driver ops include region `snapshot`, `read`, and mandatory `destructor` callbacks, with separate device and port ops types.
- Exported APIs include `devl_region_create()`, `devlink_region_create()`, `devlink_port_region_create()`, `devl_region_destroy()`, `devlink_region_destroy()`, `devlink_region_snapshot_id_get()`, `devlink_region_snapshot_id_put()`, and `devlink_region_snapshot_create()`.

## Control Flow
Region get locates a device or port region by name and fills metadata: handle, optional port index, name, size, max snapshots, and snapshot ids. Dump first walks device regions, then each port's region list while tracking dump index.

Snapshot creation validates the region, optional port, snapshot support, capacity, and optional user-specified id. It either inserts the requested id or allocates a new one, calls the driver snapshot callback, creates a snapshot under `snapshot_lock`, and emits notifications. If the id was auto-allocated, it replies with the new snapshot id. Error paths release ids, destroy data through the region destructor, or delete the newly created snapshot.

Snapshot deletion finds the snapshot under `snapshot_lock`, sends a delete notification, decrements counters, removes it from the list, calls the destructor, decrements id usage, and frees metadata.

Region read dump supports two sources: existing snapshot data or direct driver reads when `DEVLINK_ATTR_REGION_DIRECT` is set. It slices reads into 256-byte chunks, emits nested chunk data and addresses, updates dump `start_offset`, and guards against no-progress loops.

Registration allocates a region, initializes its snapshot list and lock, links it to device or port, and notifies. Destruction deletes all snapshots, removes the region, destroys the lock, notifies, and frees the object.

## Dependencies
- Includes `devl_internal.h`.
- Depends on port lookup from `port.c` for port-scoped regions.
- Uses Generic Netlink helpers, xarray allocation/storage, mutexes, lists, and devlink lock helpers.
- Relies on driver-supplied region ops to allocate snapshot data, read direct chunks, and destroy data buffers.

## Integration Points
- The generated ops table routes region get/dump/new/del/read commands here.
- Drivers can create device regions or port regions and can create snapshots asynchronously through exported APIs.
- Snapshot id get/put allows one event id to be shared across snapshots in multiple regions.
- Region notifications are replayed on devlink register/unregister via `devlink_regions_notify_register()` and `devlink_regions_notify_unregister()`.

## Risks
- Snapshot id accounting is subtle: auto/manual allocation, initial caller references, per-snapshot increments, and put/decrement must remain balanced.
- `snapshot_lock` protects snapshot list and counters; callers adding new paths must hold it consistently.
- Direct reads require region `read` support and must not be combined with snapshot id.
- Chunked dump must make progress or it returns an error to prevent infinite dump loops.
- Region destruction uses `region->ops->destructor()` even for port-backed snapshots through the unioned ops pointer; the common layout must remain compatible.

## Test/Build Signals
- Build signals include exported symbol resolution and no ops type mismatches.
- Netlink tests should cover device and port region get/dump, snapshot creation with auto and explicit ids, duplicate id rejection, capacity exhaustion, deletion, snapshot reads, direct reads, chunk addr/len bounds, and unsupported direct/snapshot operations.
- Driver tests should validate destructor calls on all failure and teardown paths and balanced snapshot id get/put use.
