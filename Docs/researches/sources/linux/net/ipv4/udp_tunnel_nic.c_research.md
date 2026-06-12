# Research: sources/linux/net/ipv4/udp_tunnel_nic.c

## Purpose
This file maintains per-netdevice UDP tunnel port offload state and synchronizes it with NIC drivers. It tracks which tunnel UDP ports are active, handles shared hardware tables, exposes dump helpers for ethtool netlink, and reacts to netdevice lifecycle events.

## Important APIs/data structures
- `struct udp_tunnel_nic_table_entry` stores port, tunnel type, flags, use count, and hardware-private byte.
- `struct udp_tunnel_nic` stores work item, owning device, mutex, sync/replay state, table count, missed-table bitmap, and table entry arrays.
- `__udp_tunnel_nic_ops` provides operations assigned to the exported `udp_tunnel_nic_ops` pointer from `udp_tunnel_stub.c`.
- Driver capability comes from `dev->udp_tunnel_nic_info`, including tables, flags, `set_port`, `unset_port`, and optional `sync_table`.

## Control flow
The late init function allocates an ordered workqueue, publishes `udp_tunnel_nic_ops` under RTNL, and registers a netdevice notifier. On `NETDEV_REGISTER`, `udp_tunnel_nic_register()` validates driver info, allocates or attaches shared `struct udp_tunnel_nic`, stores it on the device, and optionally replays current tunnel ports. On unregister it detaches shared nodes or flushes hardware state, waits for pending work when needed, frees state, and drops the device reference.

Adding a port checks device running state for open-only devices, static IANA VXLAN assumptions, family/type capability, and port/type collisions. It increments an existing matching entry or allocates a free entry and queues an add. Deleting decrements use count and queues a delete when the last user disappears. Queued operations are synchronized either per port (`set_port`/`unset_port`) or per table (`sync_table`) from ordered work under RTNL and the NIC mutex. Missed entries can trigger replay after space is freed.

## Dependencies
The file depends on netdevice notifiers, RTNL, workqueues, mutexes, ethtool netlink attributes, UDP tunnel public definitions, and VXLAN constants such as the IANA VXLAN UDP port.

## Integration points
`udp_tunnel_core.c` and tunnel drivers call the published ops via wrapper helpers. Ettool tunnel dump paths use `dump_size` and `dump_write`. NIC drivers provide `udp_tunnel_nic_info` to opt in and receive set/unset or table sync calls. Shared tables coordinate multiple devices through `udp_tunnel_nic_shared_node`.

## Risks
State transitions are subtle: pending add/delete flags, failed operations, frozen replay entries, use-count saturation, and shared-device unregister all have concurrency implications. Workqueue operations run later than tunnel notifications, so unregister must avoid freeing state while work still references it. Collision handling intentionally relies on missed/replay behavior and may defer programming a valid port.

## Test/build signals
Build signals are the late initcall, netdevice notifier registration, exported ops pointer, and GPL module metadata. Runtime signals include ethtool tunnel port dumps, driver callbacks receiving correct table/index/port/type data, NETDEV_UP/GOING_DOWN behavior for open-only devices, shared-table unregister/reassignment, warning logs for sync failures, and replay after table overflow.
