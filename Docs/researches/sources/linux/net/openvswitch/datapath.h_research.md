# Research: sources/linux/net/openvswitch/datapath.h

## Purpose
This header defines the shared Open vSwitch datapath structures, constants, callbacks, and helper macros used by the OVS implementation files. It is the main internal contract between datapath management, action execution, vports, flow tables, meters, notifications, and conntrack.

## Important APIs and Data Structures
- `struct datapath` stores flow table, vport hash buckets, per-CPU stats, network namespace, user feature bitmap, maximum headroom, meter table, and RCU upcall PID array.
- `struct ovs_skb_cb` defines OVS-private skb control-block fields: input vport, MRU, original actions length, cut length, sampling probability, and upcall PID.
- `struct dp_upcall_info` describes packet metadata sent to userspace.
- `struct ovs_net` holds per-namespace datapath list, device notification work, mask rebalance work, conntrack limit state, and label availability.
- `struct ovs_pcpu_storage` contains deferred action FIFO, cloned flow-key storage, fragmentation scratch state, recursion level, RT owner, and local lock.
- Prototypes expose datapath lookup, packet processing, upcalls, action execution, vport notifications, and locking helpers.

## Control Flow
The header expresses expected synchronization. Datapath writers use `ovs_lock()` and readers use RCU. Inline helpers such as `ovs_vport_rcu()`, `ovs_vport_ovsl_rcu()`, and `get_dp_rcu()` encode those assumptions. Packet processing stores per-packet state in `OVS_CB(skb)` and action recursion state in `ovs_pcpu_storage`.

## Dependencies
It includes kernel networking primitives, MPLS/tunnel helpers, and internal OVS headers for conntrack, flow, flow tables, meters, and internal vports. It depends on public OVS UAPI constants such as `OVSP_LOCAL` and `OVS_DP_F_*` via included types.

## Integration Points
All listed OVS C files use this header: `datapath.c` defines most prototypes, `actions.c` consumes datapath and per-CPU action state, `conntrack.c` accesses `struct ovs_net`, and `dp_notify.c` uses vport detach/build helpers. Vport and flow modules outside the listed subset also rely on these definitions.

## Risks
`struct ovs_skb_cb` must fit in `skb->cb`; datapath initialization asserts this. Changing per-CPU recursion thresholds affects action execution and deferred work behavior. Locking helper misuse can cause RCU lifetime bugs. Shared structure layout changes have broad impact across OVS modules and optional feature builds.

## Test and Build Signals
Build signals include compilation of all OVS objects and the `BUILD_BUG_ON` in datapath initialization for skb control-block size. Runtime confidence comes from datapath flow hits/misses, nested action execution, vport lookup under RCU and `ovs_lock()`, namespace lifecycle, and per-CPU upcall/deferred action behavior.
