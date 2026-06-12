# Research: sources/linux/net/devlink/port.c

## Purpose
`port.c` implements devlink port lookup, netlink serialization, port type and function management, split/unsplit and dynamic port creation/deletion commands, driver registration APIs, netdevice integration, port attributes, related-devlink handles, linecard association, and compatibility helpers for physical port names and switch ids.

## Important APIs/Data Structures
- `devlink->ports` xarray maps port index to `struct devlink_port`.
- `devlink_function_nl_policy` validates nested port function updates, including hardware address, state, caps, and max IO EQs.
- `struct devlink_port_attrs` stores flavour-specific metadata for physical, CPU, DSA, PCI PF, PCI VF, and PCI SF ports.
- Port ops callbacks provide type setting, split/unsplit, function attribute get/set, dynamic port create/delete, and related features.
- Exported APIs include `devlink_port_get_by_index()`, `devlink_port_get_from_attrs()`, `devlink_port_init()`, `devlink_port_fini()`, `devl_port_register_with_ops()`, `devlink_port_register_with_ops()`, `devl_port_unregister()`, `devlink_port_unregister()`, type setters/clearers, attribute setters, `devl_port_fn_devlink_set()`, `devlink_port_linecard_set()`, `devlink_compat_phys_port_name_get()`, and `devlink_compat_switch_id_get()`.

## Control Flow
Lookup helpers resolve `DEVLINK_ATTR_PORT_INDEX` to a registered port. Fill helpers build netlink replies by emitting the devlink handle, port index, type, desired type, optional netdev or IB names, flavour-specific attributes, nested function attributes, and linecard index.

Get and dump commands allocate or reuse skbs and call the fill routine. Set commands first apply port type changes, then nested function updates. Function updates parse nested attributes, verify the required driver ops and flavour constraints, apply hardware address/caps/max IO EQs first, and apply state last so activation happens after other configuration.

Split and unsplit validate capabilities and split count before calling driver ops. Dynamic port creation parses requested flavour/PF/controller/SF fields, calls `devlink->ops->port_new()`, replies with the created port, and rolls back by calling `port_del()` on reply failure. Port deletion calls the port's `port_del` op.

Registration initializes the port, inserts it into `devlink->ports`, schedules a delayed warning if the type remains unset, and notifies user space. Unregistration cancels the warning, sends delete notification, removes the xarray entry, and validates cleanup expectations.

Netdevice events update cached ifindex/name for Ethernet ports and clear references on unregister. Attribute setters mark `attrs_set` and populate flavour-specific fields used by netlink and compatibility name generation.

## Dependencies
- Includes `devl_internal.h`.
- Uses xarray, spin locks, delayed work, Generic Netlink helpers, Ethernet address helpers, RTNL assertions, notifier handling, and devlink notification descriptors.
- Depends on driver-supplied `struct devlink_port_ops` and device-level `struct devlink_ops`.
- Integrates with netdevice and InfiniBand device objects for type-specific serialization.

## Integration Points
- The generated ops table dispatches port get/set/new/del/split/unsplit commands here.
- Other devlink files use port lookup, including rate, region, resource, and shared buffer code.
- Related devlink handle support ties a port function to another devlink instance via callbacks registered through `devlink_rel_nested_in_add()`.
- Netdevice compatibility helpers expose devlink-derived physical port names and switch ids to networking core callers.
- Linecard association lets linecard code annotate ports with `DEVLINK_ATTR_LINECARD_INDEX`.

## Risks
- Function capability setters assume validation has confirmed callback support; bypassing validation would dereference missing ops.
- Port function state is deliberately set last; changing this order could activate incomplete function configuration.
- Hardware address validation is stricter for Ethernet ports and requires unicast `ETH_ALEN` addresses.
- Type state is protected by `type_lock`; readers and writers must preserve the locking discipline.
- Dynamic port creation rollback assumes `port_del` is available after `port_new` succeeds.
- Unregistration warns if type or reporter lists are not cleaned up, so driver teardown order matters.

## Test/Build Signals
- Build signals include exported symbol resolution and no missing netdevice/IB declarations.
- Netlink tests should cover port get/dump, type set, nested function parse failures, unsupported function ops, split count validation, new-port rollback paths, and delete.
- Driver integration tests should verify port registration/unregistration notifications, delayed type warning cancellation, netdevice rename/unregister behavior, and compatibility physical port name generation for each flavour.
