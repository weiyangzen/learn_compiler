# Research: sources/linux/include/net/switchdev.h

## Purpose
Defines the switchdev API used by bridge and network drivers to offload bridge attributes, VLAN/MDB/MRP objects, and FDB events to switch hardware.

## Important APIs/data structures
Important enums are `switchdev_attr_id`, `switchdev_obj_id`, and `switchdev_notifier_type`. Important structures include `struct switchdev_attr`, `struct switchdev_obj`, VLAN/MDB/MRP object wrappers, `struct switchdev_brport`, and notifier payloads such as `switchdev_notifier_fdb_info`, `switchdev_notifier_port_obj_info`, and `switchdev_notifier_port_attr_info`. Main APIs include bridge offload/replay helpers, `switchdev_port_attr_set()`, `switchdev_port_obj_add()`, `switchdev_port_obj_del()`, notifier registration/call helpers, and `switchdev_handle_*()` dispatch helpers.

## Control flow
Bridge or upper networking code creates an attribute/object/notifier payload and calls switchdev helpers. When `CONFIG_NET_SWITCHDEV` is enabled, the helpers notify registered drivers or replay bridge state. When disabled, inline stubs return `-EOPNOTSUPP`, `NOTIFY_DONE`, or no-op success depending on the operation. Dispatch helpers filter events by device, foreign-device checks, and driver-provided callbacks.

## Dependencies
Depends on `linux/netdevice.h`, notifiers, lists, bridge-related constants, netlink extended ACKs, and IP FIB types. Driver-side behavior is supplied through notifier blocks and callback functions.

## Integration points
Integrates bridge ports, hardware switch drivers, VXLAN/FDB propagation, VLAN filtering, STP/MST state, multicast database offload, MRP, and bridge-port offload lifecycle events.

## Risks
Object and attribute IDs must stay synchronized with bridge and driver expectations. Blocking versus atomic notifier contexts are distinct. Foreign-device filtering and no-recursion/defer flags protect multi-device topologies; mistakes can duplicate offloads or miss removals. Stub behavior under `!CONFIG_NET_SWITCHDEV` must remain compatible with callers that treat unsupported offload as nonfatal.

## Test/build signals
Build coverage comes from switchdev drivers and bridge code. Runtime signals include bridge VLAN/MDB/FDB offload tests, notifier replay on port join, extack errors for unsupported attributes, MRP offload behavior, and module builds with `CONFIG_NET_SWITCHDEV` both enabled and disabled.
