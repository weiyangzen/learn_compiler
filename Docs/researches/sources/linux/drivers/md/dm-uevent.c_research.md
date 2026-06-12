# Research: sources/linux/drivers/md/dm-uevent.c

## Purpose

This file implements Device Mapper uevent support for path state changes. It builds queued `KOBJ_CHANGE` events for failed and reinstated paths, adds DM-specific environment variables, sends the events through the kernel kobject uevent layer, and manages a slab cache for event objects.

## Important APIs/Data Structures

- `_dm_uevent_type_names[]` maps `enum dm_uevent_type` values to `enum kobject_action` and string names: `PATH_FAILED` and `PATH_REINSTATED`.
- `struct dm_uevent` stores the mapped device, kobject action, uevent environment, list node, and cached name/uuid buffers.
- `_dm_event_cache` is a `kmem_cache` used for atomic allocation of event records.
- `dm_path_uevent()` builds and queues a path uevent for a target.
- `dm_send_uevents()` drains a list of queued events, adds current DM name/uuid, and calls `kobject_uevent_env()`.
- `dm_uevent_init()` and `dm_uevent_exit()` create and destroy the slab cache.

## Control Flow

- `dm_path_uevent()` validates the event type, obtains the mapped device from the target table, calls `dm_build_path_uevent()`, and queues the resulting event through `dm_uevent_add()`.
- `dm_build_path_uevent()` allocates an event with `GFP_ATOMIC`, sets the kobject action, and populates `DM_TARGET`, `DM_ACTION`, `DM_SEQNUM`, `DM_PATH`, and `DM_NR_VALID_PATHS` environment fields. Any allocation or env failure frees the event and returns `ERR_PTR(-ENOMEM)`.
- `dm_send_uevents()` removes each event from the supplied list, copies the latest mapped-device name and uuid, appends `DM_NAME` and `DM_UUID`, sends the uevent through the supplied kobject, logs failures, and frees the event.
- Initialization creates `_dm_event_cache` and logs version `1.0.3`; exit destroys the cache.

## Dependencies

- Kernel uevent and kobject support: `struct kobject`, `struct kobj_uevent_env`, `add_uevent_var()`, and `kobject_uevent_env()`.
- Kernel list and slab-cache primitives.
- DM core helpers from `dm.h`: mapped-device lookup, event queueing, sequence number allocation, name/uuid copy, table access, and logging.
- Public enum and prototypes from `dm-uevent.h`.

## Integration Points

- Multipath or other DM path-aware targets can call `dm_path_uevent()` when path availability changes.
- DM core later calls `dm_send_uevents()` with a mapped-device event list and kobject so queued events are delivered with device identity fields.
- `EXPORT_SYMBOL_GPL()` exposes `dm_send_uevents()` and `dm_path_uevent()` to GPL DM modules.

## Risks

- Event allocation uses `GFP_ATOMIC`, so memory pressure can silently drop path events after logging an error.
- Name/uuid are copied at send time, not build time. If the mapped device is being removed, the copy can fail and the event is skipped.
- Invalid event type only logs and returns; callers do not receive a status.
- Environment buffer capacity is fixed by `kobj_uevent_env`; too many or too-long variables cause event construction or send-time augmentation to fail.

## Test/Build Signals

- Build signal: enabled `CONFIG_DM_UEVENT` must compile against DM core event helpers and export both GPL symbols.
- Runtime signal: failed and reinstated path notifications should emit uevents containing `DM_TARGET`, `DM_ACTION`, `DM_SEQNUM`, `DM_PATH`, `DM_NR_VALID_PATHS`, `DM_NAME`, and `DM_UUID`.
- Failure signal: allocation failure, env overflow, invalid event type, lost device identity, or `kobject_uevent_env()` failure should be logged and must not leak event objects.
