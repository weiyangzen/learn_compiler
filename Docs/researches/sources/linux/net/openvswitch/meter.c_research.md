# Research: sources/linux/net/openvswitch/meter.c

## Purpose
`meter.c` implements Open vSwitch datapath meters, including generic-netlink commands for features/set/get/delete and packet-time token-bucket enforcement for meter actions.

## Important APIs/Data Structures
- `meter_policy` and `band_policy` validate meter and band netlink attributes.
- `dp_meter_instance` helpers allocate, resize, insert, remove, and free the RCU-published meter pointer array.
- `lookup_meter()` finds a meter by ID through a simple modulo hash.
- `dp_meter_create()` parses netlink attributes into a flexible `struct dp_meter` with one or more bands, initial buckets, stats, and max delta.
- `ovs_meter_cmd_features()`, `ovs_meter_cmd_set()`, `ovs_meter_cmd_get()`, and `ovs_meter_cmd_del()` implement generic-netlink operations.
- `ovs_meter_execute()` updates token buckets and returns whether a drop band was triggered.
- `dp_meter_genl_family` registers the OVS meter family, operations, and multicast group.
- `ovs_meters_init()` and `ovs_meters_exit()` manage per-datapath meter tables.

## Control Flow
Userspace creates a meter through `OVS_METER_CMD_SET`, which parses attributes, detaches any old meter with the same ID, attaches the new meter, and replies with old stats when available. Packet execution looks up the meter, locks it, refills band buckets according to elapsed milliseconds, charges the packet cost in bits or thousandths of a packet, updates aggregate/band stats, and signals a drop for `OVS_METER_BAND_TYPE_DROP`.

## Dependencies
The file depends on generic netlink, netlink policies, skb/openvswitch UAPI, RCU, and local `datapath.h` and `meter.h`. It uses `get_dp()` and `ovs_lock()` from datapath infrastructure.

## Integration Points
`flow_netlink.c` validates meter actions as a `u32` meter ID. Action execution outside this subset calls `ovs_meter_execute()` and drops when it returns true. Datapath initialization and teardown call `ovs_meters_init()` and `ovs_meters_exit()`.

## Risks
Meter lookup uses `id % n_meters` and assumes IDs are allocated to avoid collisions; a collision returns `-EBUSY` at attach. Resizing preserves slots rather than rehashing to avoid moving live meters. The local source text includes duplicated lines in `ovs_meter_cmd_reply_stats()` and `ovs_meter_cmd_del()`, which are direct build-risk signals in this repository copy. Token-bucket arithmetic caps elapsed time with `max_delta_t` to avoid overflow, so changes to units must preserve that invariant.

## Test/Build Signals
Build signals include generic-netlink family registration and compiler diagnostics for duplicated source. Runtime tests should cover features reporting, set/get/delete with stats retention and clear flag, max-meter enforcement, hash collision behavior, table growth/shrink, kbps versus packet-rate meters, burst refill, missing meter IDs, and concurrent packet execution under spinlock protection.
