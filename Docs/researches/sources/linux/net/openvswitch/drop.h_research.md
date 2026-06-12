# Research: sources/linux/net/openvswitch/drop.h

## Purpose
`drop.h` centralizes Open vSwitch datapath drop reasons and provides the local wrapper used to free SKBs with a subsystem-specific drop reason. It keeps OVS drop accounting compatible with the kernel's `skb_drop_reason` infrastructure.

## Important APIs/Data Structures
`OVS_DROP_REASONS(R)` is an X-macro list used to define OVS-specific reasons such as action errors, explicit drops, meter drops, recursion limits, fragmented packet failures, conntrack failures, and TTL failures.

`enum ovs_drop_reason` anchors the reason namespace at `SKB_DROP_REASON_SUBSYS_OPENVSWITCH << SKB_DROP_REASON_SUBSYS_SHIFT`, then appends the OVS reasons and `OVS_DROP_MAX`.

`ovs_kfree_skb_reason()` is the exported inline helper for OVS code paths that need to drop an SKB with one of these reasons.

## Control Flow
The file has no runtime state. Callers choose an `enum ovs_drop_reason` and pass it to `ovs_kfree_skb_reason()`, which casts it to `u32` and calls `kfree_skb_reason()`.

## Dependencies
The file depends on `linux/skbuff.h` for `struct sk_buff` and on `net/dropreason.h` for subsystem drop-reason encoding and `kfree_skb_reason()`.

## Integration Points
Action execution, meter handling, conntrack handling, and packet validation code can use these constants to make OVS drops visible through generic kernel drop monitoring. The reasons are also included by `flow_netlink.c`, where action validation and action-copy paths can refer to OVS drop semantics.

## Risks
The enum values are ABI-adjacent observability data: reordering entries can change what tracing or drop-monitor tooling reports. New drop reasons must remain within the subsystem range and should be added through the X-macro so enum generation stays consistent.

## Test/Build Signals
Build signals are compile-time: the header must compile wherever included and the enum base must match the kernel drop-reason definitions. Runtime validation should use packet drop monitoring or tracepoints to confirm OVS paths report the intended reason instead of generic SKB frees.
