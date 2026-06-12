# Research: sources/linux/net/devlink/core.c

## Purpose
`core.c` implements devlink instance lifetime, registration, global lookup, namespace teardown handling, nested devlink relationship tracking, exported core accessors/locking helpers, tracepoint exports, and subsystem initialization.

## Important APIs/Data Structures
The global `devlinks` xarray stores all allocated devlink instances and uses `DEVLINK_REGISTERED` as a visibility mark. `struct devlink_rel` and the private `devlink_rels` xarray track relationships between nested devlink instances and parent devlink objects.

Exported APIs include `devlink_priv()`, `priv_to_devlink()`, `devlink_to_dev()`, `devlink_bus_name()`, `devlink_dev_name()`, `devlink_dev_driver_name()`, `devlink_net()`, `devl_lock()`, `devl_trylock()`, `devl_unlock()`, `devl_register()`, `devlink_register()`, `devl_unregister()`, `devlink_unregister()`, `devlink_alloc_ns()`, and `devlink_free()`.

Internal integration APIs include `devlinks_xa_find_get()`, `devlinks_xa_lookup_get()`, `devlink_rel_nested_in_add()`, `devlink_rel_nested_in_clear()`, `devlink_rel_nested_in_notify()`, and `devlink_rel_devlink_handle_put()`.

## Control Flow
Allocation creates a flex-sized `struct devlink`, allocates an xarray index, takes a parent device reference or creates an index-based name, initializes all object lists/xarrays/locks, stores the namespace, validates reload ops, and starts with a single reference. Registration marks the instance visible in `devlinks`, sends registration notifications, and notifies any object this devlink is nested into.

Unregistration sends unregister notifications, clears the registered mark, and tears down nested relationship state. Freeing asserts that registered state is gone and object lists/xarrays are empty, destroys child xarrays, removes the devlink index, and drops the final reference through RCU work.

Nested relationship changes allocate a relationship object, mark it in use, and schedule delayed work that locks the parent devlink when possible, runs cleanup if the relation was cleared, and emits parent-object notifications. Namespace pre-exit iterates registered devlinks in the dying namespace and tries to reload them into `init_net`.

## Dependencies
The file depends on generic netlink registration, pernet operations, netdevice notifiers, xarray, refcounting, RCU workqueues, device references/locks, devlink tracepoints, and many internal devlink feature notification functions declared in `devl_internal.h`.

## Integration Points
Drivers allocate, register, unregister, and free devlink instances through these APIs. Netlink lookup code depends on the registered xarray mark and refcounting. Feature files use the devlink lock and initialized object lists. Namespace teardown uses devlink reload support from `dev.c`, and nested linecard/devlink relationships feed netlink nested-handle emission.

## Risks
The registered xarray mark is the userspace visibility barrier; setting or clearing it out of order can expose half-initialized or half-destroyed instances. Object lists must be empty before `devlink_free()`, so feature teardown ordering is critical. Nested relationship work intentionally retries lock acquisition, which can delay notifications or cleanup if locking is unhealthy. This source copy contains a duplicate local declaration in `devlink_rel_devlink_handle_put()`, which should be caught by compiler validation.

## Test/Build Signals
Validation should cover devlink register/unregister/free ordering, lockdep assertions, namespace teardown reload into `init_net`, nested devlink attach/detach notifications, netdevice notifier registration, generic netlink family registration, and compilation with warnings treated seriously for duplicate declarations or object-list cleanup warnings.
