# Research: sources/linux/net/openvswitch/datapath.c

## Purpose
This file implements the core Open vSwitch kernel datapath. It owns datapath creation/destruction, flow-table command handling, vport command handling, packet execute/upcall handling, datapath stats, generic netlink family registration, per-network-namespace lifecycle, mask-cache rebalancing, and module initialization/cleanup.

## Important APIs and Data Structures
- Exported globals and helpers include `ovs_net_id`, `ovs_lock()`, `ovs_unlock()`, `ovs_dp_name()`, `ovs_lookup_vport()`, `ovs_dp_process_packet()`, `ovs_dp_upcall()`, `ovs_dp_detach_port()`, `ovs_dp_get_upcall_portid()`, and `ovs_vport_cmd_build_info()`.
- Generic netlink families include packet, flow, datapath, vport, meter, and optional CT limit families.
- Policies and ops arrays define command validation and handlers for packet execute, flow new/set/get/del/dump, datapath new/set/get/del/dump, and vport new/set/get/del/dump.
- Per-namespace `struct ovs_net` stores datapath list, notify work, mask rebalance work, and conntrack limit state.

## Control Flow
Incoming packets enter `ovs_dp_process_packet()` with a precomputed flow key. It looks up the flow table, sends misses to userspace through `ovs_dp_upcall()`, or updates flow stats and executes cached actions with `ovs_execute_actions()`. Upcalls choose direct or GSO packet queuing and update vport upcall success/failure and datapath lost counters.

Userspace packet execute commands rebuild an skb and temporary flow from netlink attributes, look up the datapath and input vport, then run the supplied actions. Flow commands parse keys, masks, UFIDs, and actions, update the flow table under `ovs_lock()`, and send replies/notifications as needed. Datapath commands allocate or destroy flow tables, stats, vport hash buckets, meters, local internal vport, user features, and upcall PID arrays. Vport commands create, update, delete, get, or dump vports and adjust datapath headroom.

Module initialization allocates per-CPU action storage, registers internal devices, flow/vport/meter subsystems, generic netlink families, netdevice notifier, pernet ops, and drop reasons. Per-net init initializes OVS namespace state, conntrack, and delayed mask rebalance work.

## Dependencies
The file depends on generic netlink, OVS UAPI, flow and flow-netlink code, action execution, meter support, vports, internal devices, net namespaces, RCU, per-CPU stats, netdevice notifier integration, conntrack namespace hooks, and drop reason registration.

## Integration Points
`actions.c` is called for matched flows and packet execute. `dp_notify.c` uses exported vport/detach/build helpers to remove unregistered devices. `conntrack.c` initializes per-net CT state and optional CT limit family. Vport implementations attach netdevices to datapaths. Userspace `ovs-vswitchd` talks to the generic netlink families exposed here.

## Risks
Locking is central: writes use `ovs_mutex`, reads use RCU, and RT action execution uses per-CPU local locks. Datapath destruction must detach non-local ports before the local port and defer freeing through RCU. Upcall portid selection can drop packets if no userspace handler is configured. Netlink dump state must remain valid under RCU or `ovs_lock()`. The module init error path must unwind subsystems in reverse order to avoid leaked registrations.

## Test and Build Signals
Build signals include successful OVS module compilation across optional conntrack, meter, tunnel, and PSAMPLE configurations. Runtime signals include datapath create/delete, vport add/remove/set/dump, flow add/update/delete/dump with UFID and key identifiers, packet execute, upcall delivery for misses and actions, GSO upcalls, per-CPU upcall PID dispatch, namespace teardown, mask-cache rebalance, and module load/unload.
