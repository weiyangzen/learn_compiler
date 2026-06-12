# Research: sources/linux/net/openvswitch/meter.h

## Purpose
`meter.h` defines Open vSwitch datapath meter state and declares meter lifecycle and execution APIs. Meters implement rate-based packet or bit policing for OVS actions.

## Important APIs/Data Structures
`struct dp_meter_band` stores a band type, rate, burst size, token bucket, and band statistics. `struct dp_meter` stores lock, RCU head, meter ID, kbps/stat flags, band count, max refill interval, last-used timestamp, aggregate stats, and flexible band array.

`struct dp_meter_instance` is an RCU-protected pointer array indexed by a hash of meter ID. `struct dp_meter_table` owns the current instance, count, and maximum allowed meters.

Public APIs are `ovs_meters_init()`, `ovs_meters_exit()`, and `ovs_meter_execute()`. `dp_meter_genl_family` exposes the generic-netlink meter command family.

## Control Flow
Datapath initialization calls `ovs_meters_init()` to allocate the minimum meter table. Action execution calls `ovs_meter_execute()` with a meter ID to update token buckets and decide whether the caller should drop the SKB. Datapath teardown calls `ovs_meters_exit()` to release all meters and the table instance.

## Dependencies
The header depends on Open vSwitch UAPI meter definitions, SKB types, kernel bits helpers, and `flow.h` for the execution signature. It forward-declares `struct datapath`.

## Integration Points
`meter.c` implements the API and generic-netlink commands. `flow_netlink.c` validates `OVS_ACTION_ATTR_METER` action length and allows missing meters to be ignored. Datapath action execution uses `ovs_meter_execute()` and should pair drops with OVS drop reason accounting.

## Risks
The current constants allow one band per meter and cap total meters by memory and `DP_METER_NUM_MAX`. Because `dp_meter_instance` is hash-indexed by `id % n_meters`, resizing and collision behavior must remain consistent with userspace meter ID allocation assumptions.

## Test/Build Signals
Build signals include consistency with Open vSwitch meter UAPI constants. Runtime tests should cover meter set/get/delete/features commands, packet-per-second and kbps modes, burst behavior, missing meter no-op behavior, and datapath cleanup with installed meters.
