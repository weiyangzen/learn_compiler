# Research: sources/linux/include/trace/events/napi.h

## Purpose
Defines the `napi` trace system for polling and dynamic queue limit stalls in the networking receive/transmit path.

## Important APIs/Data Structures
`TRACE_EVENT(napi_poll)` records a `struct napi_struct *`, work count, budget, and NAPI state. `TRACE_EVENT(dql_stall_detected)` records a stalled `struct net_device *`, queue index, stall duration, and limit counters from byte queue limiting.

## Control Flow
Network drivers and core networking call the tracepoints around NAPI poll completion or DQL stall detection. The fast assignment stores identity and counters; `TP_printk` emits compact diagnostics for poll pressure and queue-limit stalls.

## Dependencies
Includes `linux/netdevice.h`, `linux/tracepoint.h`, and `linux/ftrace.h`. It depends on NAPI and netdev structures being visible at include time.

## Integration Points
The generated `trace_napi_poll()` and `trace_dql_stall_detected()` hooks are consumed by ftrace, perf, and BPF tracing to correlate driver poll loops with packet backlog and queue throttling.

## Risks
NAPI pointers are printed as identifiers and must not be interpreted as stable object IDs after teardown. DQL stall diagnostics rely on queue index and counters supplied by callers; incorrect call placement can misidentify the stalled queue.

## Test/Build Signals
A kernel build validates the trace event schema. Runtime validation is enabling `napi:napi_poll` during receive load and observing work/budget values, or enabling DQL stall detection and seeing queue-specific stall events.
