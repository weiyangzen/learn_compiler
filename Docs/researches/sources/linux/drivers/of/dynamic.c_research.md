# Research: sources/linux/drivers/of/dynamic.c

## Purpose
`dynamic.c` implements runtime Device Tree mutation. It provides node reference helpers, OF reconfiguration notifiers, attach/detach operations, dynamic node/property allocation, and changeset apply/revert machinery used by overlays and other dynamic-tree users.

## Important APIs/Data Structures
- Refcounting: `of_node_get()`, `of_node_put()`, `of_node_release()`.
- Notification: `of_reconfig_notifier_register()`, `of_reconfig_notifier_unregister()`, `of_reconfig_notify()`, `of_reconfig_get_state_change()`, `of_property_notify()`.
- Tree mutation: `of_attach_node()`, `of_detach_node()`, internal `__of_attach_node()`, `__of_detach_node()`.
- Allocation: `__of_prop_dup()`, `__of_prop_free()`, `__of_node_dup()`, `of_changeset_create_node()`.
- Changeset core: `of_changeset_init()`, `of_changeset_destroy()`, `of_changeset_apply()`, `of_changeset_revert()`, `of_changeset_action()`.
- Convenience property builders: `of_changeset_add_prop_string()`, `of_changeset_add_prop_string_array()`, `of_changeset_add_prop_u32_array()`, `of_changeset_add_prop_bool()`, `of_changeset_update_prop_string()`.

## Control Flow
Public mutation APIs take `of_mutex`. Attach initializes name and phandle fields for non-overlay nodes, links the node under its parent, clears `OF_DETACHED`, marks the fwnode as not a device, then attaches sysfs. Detach removes the node from the sibling list, sets `OF_DETACHED`, invalidates any matching phandle-cache entry, then detaches sysfs.

Changesets collect ordered `of_changeset_entry` objects with node references. Apply walks entries forward and performs raw mutations; on failure it walks already-applied entries backward and reverts them. After successful mutation it drops `of_mutex`, emits notifiers, and reacquires the mutex. Revert walks entries backward, applies inverted operations, and emits inverted notifiers. Destroy waits for pending device-link removals, then destroys entries in reverse.

## Dependencies
This file depends on kobject refcounts, blocking notifier chains, device links, OF core globals and unlocked helpers from `base.c`, sysfs helpers from `kobj.c`, procfs include context, fwnode link cleanup, and overlay flags defined in public OF headers.

## Integration Points
Overlay code builds changesets and relies on apply/revert semantics. Platform-device population uses reconfiguration notifiers to create or destroy devices when node status changes. Sysfs representation is updated through `kobj.c`. Phandle lookups in `base.c` rely on detach invalidating the phandle cache.

## Risks
The node lifetime rules are strict: releasing an attached dynamic node is treated as an error, and overlay nodes must not reach zero refcount before the overlay changeset is freed. Changeset apply can leave unknown live-tree state if both apply and revert operations fail; comments explicitly document that risk. Notifiers run after raw tree mutation, so notifier failures cannot undo the structural change here. `__of_prop_dup()` allocates zero-byte boolean property values, a deliberate compatibility behavior that callers must preserve.

## Test/Build Signals
Build coverage depends on `CONFIG_OF_DYNAMIC` and overlay users. Runtime diagnostics are strong: bad refcounting, premature overlay release, unexpected overlay properties, detached-node warnings, apply/revert errors, and notifier errors are logged. KUnit overlay helpers in this subset exercise overlay apply/removal when enabled.
