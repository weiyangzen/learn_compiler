# Research: sources/linux/drivers/block/drbd/drbd_state_change.h

## Purpose
`drbd_state_change.h` defines the in-memory snapshot format used to record old and new DRBD state across resources, devices, connections, and peer devices. The structures are the payload contract between state transition code and notification/broadcast code.

## Important APIs/Data Structures
- `struct drbd_resource_state_change`: captures resource-level role and suspension flags as `[OLD]` and `[NEW]`.
- `struct drbd_device_state_change`: captures local disk state transition for one `drbd_device`.
- `struct drbd_connection_state_change`: captures connection state and peer role for one `drbd_connection`.
- `struct drbd_peer_device_state_change`: captures peer disk state, replication state, and resync suspension flags for one peer-device relationship.
- `struct drbd_state_change`: variable-sized top-level container with counts plus pointer slices into contiguous arrays for devices, connections, and peer devices.
- Helper declarations: `remember_old_state()`, `copy_old_to_new_state_change()`, `forget_state_change()`.
- Notification declarations: `notify_resource_state_change()`, `notify_connection_state_change()`, `notify_device_state_change()`, `notify_peer_device_state_change()`.

## Control Flow
- The header defines no executable flow, but the intended lifecycle is clear from the API:
  1. `remember_old_state()` snapshots current state before mutation.
  2. The implementation updates live state and later fills `[NEW]`.
  3. Notification helpers consume the structure to emit changes.
  4. `forget_state_change()` drops held references and frees the snapshot.
- `copy_old_to_new_state_change()` supports callers that need a no-op or fallback “new equals old” snapshot state.

## Dependencies
- Depends on DRBD core types such as `drbd_resource`, `drbd_device`, `drbd_connection`, `drbd_peer_device`, and notification enums.
- Uses `struct list_head` and `gfp_t`, so it assumes Linux kernel list and allocation facilities are available from surrounding includes.

## Integration Points
- `drbd_state.c` is the main producer and consumer: it allocates these snapshots, fills them around `_drbd_set_state()` and `_conn_request_state()`, then broadcasts them.
- Userspace-facing notification paths use the per-entity change structures to build `resource_info`, `connection_info`, `device_info`, and `peer_device_info`.
- The layout is optimized for many-to-many resource/device/connection relationships, especially the flattened `n_devices * n_connections` peer-device matrix.

## Risks
- The top-level structure uses pointer slices into one contiguous allocation, so any sizing or indexing error corrupts every sub-array interpretation.
- Peer-device snapshots assume a stable device/connection enumeration order between old-state capture and new-state fill.
- The API requires careful reference management because snapshots hold live object pointers until `forget_state_change()` runs.

## Test/Build Signals
- The header’s main build signal is whether all state-change producers and notification consumers agree on structure layout and function prototypes.
- Runtime signals come from correct notification emission: if old/new comparisons are wrong, listeners either miss changes or see false positives.
- Reference release through `forget_state_change()` is a key stability signal because leaks or premature frees would show up as lifetime bugs rather than compile failures.
