# Research: sources/linux/net/switchdev/switchdev.c

## Purpose
`switchdev.c` implements the switch device core API used to propagate bridge, FDB, VLAN, MDB, MRP, and port-attribute events between core networking and switchdev-capable drivers. It also supports deferred switchdev operations and helper traversal across stacked net devices such as bridges and LAGs.

## Important APIs/Data Structures
The deferred operation queue uses `struct switchdev_deferred_item`, a global `deferred` list, `deferred_lock`, and `deferred_process_work`. Public APIs include `switchdev_port_attr_set()`, `switchdev_port_obj_add()`, `switchdev_port_obj_del()`, `switchdev_port_obj_act_is_deferred()`, notifier registration/unregistration, `call_switchdev_notifiers()`, `call_switchdev_blocking_notifiers()`, FDB propagation helpers, port object add/delete helpers, port attribute set helpers, and bridge offload/unoffload/replay helpers.

Notifier state is split into an atomic notifier chain and a blocking raw notifier chain. `struct switchdev_nested_priv` carries traversal callbacks for finding lower switchdev devices and filtering foreign devices.

## Control Flow
Immediate object and attribute operations assert RTNL and call blocking switchdev notifiers. Deferred operations copy the object or attribute into a queued item, hold a netdev reference, schedule work, and later process the operation under RTNL. FDB and object propagation recursively walk lower devices, avoid recursing across bridge masters in some paths, and optionally replicate events for foreign devices in the same bridge. Bridge port offload APIs emit specific blocking notifications for offload, unoffload, and replay.

## Dependencies
The file depends on netdevice stacking APIs, notifier chains, RTNL locking, bridge helpers, VLAN/MDB object types from `<net/switchdev.h>`, workqueues, netdev reference tracking, and Ethernet address helpers.

## Integration Points
Drivers register switchdev notifier blocks and use helper callbacks to handle only devices they own. Bridge code and other networking components call port object/attribute APIs to request hardware offload. Exported symbols make these helpers available across networking modules.

## Risks
Locking is central: immediate paths require RTNL, deferred queue manipulation uses a spinlock, and RCU variants are used for FDB traversal. Object copying must match exact object size or deferred data can be truncated. Foreign-device propagation can duplicate or miss events if callbacks are wrong. Error handling distinguishes `-EOPNOTSUPP` from real failures, so drivers must return consistent codes. The source also contains duplicated-looking statements in a few places, which are worth build-reviewing in this subset.

## Test/Build Signals
Useful signals include successful `switchdev.o` compilation, exported symbol resolution, bridge VLAN/MDB/FDB offload tests with switchdev drivers, deferred operation flushing through `switchdev_deferred_process()`, bridge port offload replay, and lockdep coverage for RTNL/notifier interactions.
