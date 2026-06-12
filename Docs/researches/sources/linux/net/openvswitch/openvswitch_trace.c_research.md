# Research: sources/linux/net/openvswitch/openvswitch_trace.c

## Purpose
`openvswitch_trace.c` instantiates the Open vSwitch tracepoints declared in `openvswitch_trace.h`. It is the one compilation unit that defines tracepoint storage by setting `CREATE_TRACE_POINTS`.

## Important APIs/Data Structures
- `CREATE_TRACE_POINTS` causes tracepoint definitions from `openvswitch_trace.h` to emit actual tracepoint objects.
- The include is guarded by `#ifndef __CHECKER__` because sparse is not expected to process the tracepoint macro expansion cleanly.

## Control Flow
There is no runtime logic. During compilation, this file includes `<linux/module.h>`, defines `CREATE_TRACE_POINTS`, and includes the trace header to instantiate `ovs_do_execute_action` and `ovs_dp_upcall`.

## Dependencies
It depends directly on `openvswitch_trace.h` and indirectly on the datapath, skb, netlink, and flow-key types referenced by the tracepoint declarations.

## Integration Points
Trace call sites in datapath or action code include the trace header normally and emit events. This file ensures the linker has a single definition of those events.

## Risks
Tracepoint headers must be included from exactly one `CREATE_TRACE_POINTS` translation unit. Moving or duplicating this file can cause missing or duplicate tracepoint definitions. Sparse exclusion means static-analysis coverage of the macro-expanded definitions is intentionally limited.

## Test/Build Signals
Build signals are linker success for Open vSwitch tracepoints and generated trace event files under ftrace. Runtime signals include enabling `openvswitch:ovs_do_execute_action` or `openvswitch:ovs_dp_upcall` and observing event records during packet action execution or upcalls.
