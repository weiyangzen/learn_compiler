# Research: sources/linux/net/devlink/resource.c

## Purpose
`resource.c` implements devlink resources: hierarchical driver-declared capacities with configurable pending sizes, optional occupancy reporting, validation, netlink dump/set commands, and device/port resource registration APIs.

## Important APIs/Data Structures
- `struct devlink_resource` stores name, id, active size, pending `size_new`, `size_valid`, parent pointer, size constraints, child list, occupancy callback, and callback private data.
- Device resources live on `devlink->resource_list`; port resources live on `devlink_port->resource_list`.
- `struct devlink_resource_size_params` defines min, max, granularity, and unit.
- Occupancy is provided through `devlink_resource_occ_get_t`.
- Exported APIs include `devl_resource_register()`, `devl_resources_unregister()`, `devlink_resources_unregister()`, `devl_resource_size_get()`, `devl_resource_occ_get_register()`, `devl_resource_occ_get_unregister()`, `devl_port_resource_register()`, and `devl_port_resources_unregister()`.

## Control Flow
Resource set validates required resource id and size attributes, finds the resource recursively, checks min/max/granularity constraints, writes `size_new`, validates children against the new parent size, and validates the parent if present. This stages the change; `devl_resource_size_get()` later returns `size_new` and updates active `size`.

Resource serialization recursively emits nested resource attributes: name, size, id, optional size_new, optional occupancy, size parameters, child validity, and nested child lists. The do-form dump can send multiple multipart messages manually when one skb fills. The dumpit path uses `devlink_nl_dumpit()` state, supports device and port scopes through `DEVLINK_ATTR_RESOURCE_SCOPE_MASK`, and tracks both resource index and port index across callbacks.

Registration recursively attaches new resources either at top level or under a parent id, rejects duplicate ids, initializes size state, copies constraints, and appends to the selected list. Unregistration recursively frees all child resources.

## Dependencies
- Includes `devl_internal.h`.
- Uses list recursion, Generic Netlink helpers, `devlink_nl_put_u64()`, devlink locking assertions, and port `resource_list` initialized in `port.c`.
- Depends on `uapi/linux/devlink.h` resource attributes and scope mask values.

## Integration Points
- The generated ops table routes `DEVLINK_CMD_RESOURCE_SET` and `DEVLINK_CMD_RESOURCE_DUMP` here.
- Drivers register resource trees before exposing them to user space and call `devl_resource_size_get()` during reload or reconfiguration to apply pending sizes.
- Occupancy callbacks let drivers publish live usage values in resource dumps.
- Port resource APIs integrate with devlink ports and port-scoped dumps.

## Risks
- Recursive traversal can become expensive or deep if drivers create large hierarchies.
- `size_valid` only checks immediate child totals against parent `size_new`; validation must be run recursively before applying changes.
- Multi-attribute state can become pending after `RESOURCE_SET`; callers must understand that reload/application is separate.
- Occupancy callbacks are invoked during dump and must be safe under the surrounding devlink locking context.
- Scope mask validation rejects an empty mask; missing scope means both device and port resources are considered.

## Test/Build Signals
- Build signals include exported symbol resolution and no type issues around occupancy callbacks.
- Netlink tests should cover resource set size min/max/granularity failures, parent-child overcommit invalidity, do and dumpit resource dumps, device-only/port-only scope masks, empty scope rejection, and occupancy inclusion.
- Driver tests should verify registration duplicate rejection, nested parent lookup, unregister cleanup, and size application through `devl_resource_size_get()`.
