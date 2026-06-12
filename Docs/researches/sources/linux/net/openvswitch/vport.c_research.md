# Research: sources/linux/net/openvswitch/vport.c

## Purpose
`vport.c` implements the generic Open vSwitch virtual port subsystem: vport type registration, name lookup, allocation/free, creation/deletion dispatch, stats retrieval, upcall port ID management, ingress handoff, and egress transmission checks.

## Important APIs/Data Structures
- `vport_ops_list` is the global registered vport-type list protected by `ovs_mutex`.
- `dev_table` is a 1024-bucket RCU hash table mapping `(netns, name)` to vports.
- `ovs_vport_init()` and `ovs_vport_exit()` allocate/free the name hash table.
- `__ovs_vport_ops_register()` and `ovs_vport_ops_unregister()` manage vport type plugins.
- `ovs_vport_locate()` finds a vport by network namespace and name.
- `ovs_vport_alloc()` and `ovs_vport_free()` allocate the base object, per-CPU upcall stats, and upcall port IDs.
- `ovs_vport_add()`, `ovs_vport_set_options()`, and `ovs_vport_del()` dispatch to type-specific `vport_ops`.
- `ovs_vport_get_stats()` and `ovs_vport_get_upcall_stats()` expose netdevice and upcall counters.
- `ovs_vport_set_upcall_portids()`, `ovs_vport_get_upcall_portids()`, and `ovs_vport_find_upcall_portid()` manage miss-upcall socket selection.
- `ovs_vport_receive()` extracts a flow key and passes the skb to datapath processing.
- `ovs_vport_send()` validates MAC protocol and MTU before calling the vport send op.

## Control Flow
Initialization creates the hash table and vport types register `vport_ops`. Adding a port looks up the matching ops, pins the module, calls the type-specific create method, and inserts the vport into `dev_table`. Ingress paths call `ovs_vport_receive()`, which initializes `OVS_CB`, handles netns crossing, extracts a flow key, and calls `ovs_dp_process_packet()`. Egress paths call `ovs_vport_send()`, which validates device type, packet length versus MTU, sets `skb->dev`, and dispatches to `ops->send()`.

## Dependencies
The file depends on Linux netdevice, jhash, RCU, RTNL-related headers, compat/net namespace support, and local `datapath.h`, `vport.h`, and `vport-internal_dev.h`.

## Integration Points
`vport-netdev.c`, `vport-internal_dev.c`, and tunnel vport modules register `struct vport_ops` here. `flow.c` is used indirectly through `ovs_flow_key_extract()`. Datapath processing outside this subset owns `ovs_dp_process_packet()`, `ovs_dp_get_net()`, and datapath port arrays.

## Risks
Locking rules are strict: type registration and mutation require `ovs_mutex`, while lookup supports RCU readers. Upcall port IDs must be non-empty u32 arrays and not exceed `nr_cpu_ids`. `ovs_vport_add()` may drop and reacquire `ovs_mutex` while requesting a module, returning `-EAGAIN` so callers restart safely. MTU checks in `ovs_vport_send()` drop oversized non-GSO packets.

## Test/Build Signals
Runtime signals include module registration/unregistration of vport types, add/delete/locate by name, upcall PID array round-trip, hash-based upcall selection, packet receive into datapath, packet send/drop over MTU, and teardown without stale RCU hash entries.
