# Research: sources/linux/net/openvswitch/dp_notify.c

## Purpose
This file handles Open vSwitch datapath cleanup when backing netdevices are unregistered. It listens for netdevice events, detaches affected OVS netdev vports, and multicasts vport deletion notifications to userspace.

## Important APIs and Data Structures
- `ovs_dp_device_notifier` is the exported netdevice notifier block.
- `dp_device_event()` responds to `NETDEV_UNREGISTER` for non-internal OVS ports.
- `ovs_dp_notify_wq()` scans datapaths and removes vports whose devices are no longer OVS ports.
- `dp_detach_port_notify()` builds an `OVS_VPORT_CMD_DEL` message, detaches the vport, and multicasts the notification on `dp_vport_genl_family`.

## Control Flow
When a netdevice unregister event arrives, the notifier ignores internal OVS devices, resolves the netdev vport, immediately detaches netdev state through `ovs_netdev_detach_dev()`, and queues per-namespace `dp_notify_work`. The work function takes `ovs_lock()`, iterates all datapaths and vport hash buckets, skips internal vports, and calls `dp_detach_port_notify()` for devices that no longer satisfy `netif_is_ovs_port()`.

`dp_detach_port_notify()` builds the netlink deletion message before detaching the vport, because it needs vport metadata for the notification. If message allocation/fill fails, it reports an error through the vport generic netlink family.

## Dependencies
The file depends on netdevice notifier APIs, generic netlink multicast, OVS datapath helpers from `datapath.h`, internal device detection, and netdev vport helpers from `vport-netdev.h`.

## Integration Points
`datapath.c` registers `ovs_dp_device_notifier` during module initialization and initializes `ovs_net->dp_notify_work` for each namespace. Vport deletion uses `ovs_dp_detach_port()` and notification building uses `ovs_vport_cmd_build_info()` from datapath code.

## Risks
The notification must be built before detaching the vport; reversing that order would lose metadata or access freed state. The scan runs asynchronously after unregister, so it rechecks `netif_is_ovs_port()` instead of relying solely on the original notifier state. Workqueue cleanup during namespace exit must cancel this work after datapaths/vports are detached to avoid stale references.

## Test and Build Signals
Build signals include successful linkage of the notifier with datapath and vport helpers. Runtime tests should unregister a netdevice attached as an OVS vport and verify the vport is detached, userspace receives `OVS_VPORT_CMD_DEL`, internal vports are ignored, and namespace/module teardown cancels pending notification work.
