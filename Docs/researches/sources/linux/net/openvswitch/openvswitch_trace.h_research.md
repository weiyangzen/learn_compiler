# Research: sources/linux/net/openvswitch/openvswitch_trace.h

## Purpose
`openvswitch_trace.h` declares ftrace trace events for key Open vSwitch datapath operations: action execution and datapath upcalls. It captures packet, datapath, flow-key, action, and upcall metadata for observability.

## Important APIs/Data Structures
- `TRACE_EVENT(ovs_do_execute_action, ...)` records datapath pointer/name, skb device and sizing, GSO fields, flow hash, recirculation ID, key validity, conntrack fields, action type/length/data, and whether the action is last.
- `TRACE_EVENT(ovs_dp_upcall, ...)` records datapath and skb fields plus key metadata, upcall command, port ID, and MRU.
- `TRACE_INCLUDE_PATH` and `TRACE_INCLUDE_FILE` configure tracepoint code generation for `openvswitch_trace.c`.

## Control Flow
Call sites pass the current datapath, skb, key, and action or upcall info. The tracepoint macros copy selected fields into trace entries and format them through `TP_printk()`. The header ends by including `<trace/define_trace.h>` outside the include guard, as required by kernel tracepoint generation.

## Dependencies
It includes `<linux/tracepoint.h>` and local `datapath.h`. It relies on `ovs_dp_name()`, `struct dp_upcall_info`, skb fields, netlink attribute helpers, and `SW_FLOW_KEY_INVALID` from the datapath/flow include chain.

## Integration Points
`openvswitch_trace.c` instantiates these events. Datapath action execution and upcall paths outside this subset emit them for ftrace/perf consumers.

## Risks
Tracepoint fields are observability ABI-like: renaming fields or changing formatting can break user tooling. The tracepoint dereferences `skb->dev`, `key`, and netlink action attributes, so call sites must pass live, initialized objects.

## Test/Build Signals
Build signals include successful trace event generation. Runtime signals include enabling the two events in tracing and verifying fields such as datapath name, device name, flow hash, recirc ID, action type, and upcall command during OVS traffic.
