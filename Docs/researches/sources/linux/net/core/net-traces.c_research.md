# Research: sources/linux/net/core/net-traces.c

## Purpose

`net-traces.c` centralizes networking tracepoint definition instantiation. By defining `CREATE_TRACE_POINTS` once and including the networking trace event headers, it emits the tracepoint storage and exports selected tracepoints for GPL modules.

## Important APIs/Data Structures

- `CREATE_TRACE_POINTS` causes included `<trace/events/...>` headers to instantiate tracepoints instead of only declaring them.
- Included trace event families cover skb, generic net events, NAPI, socket, UDP, TCP, FIB, qdisc, optional bridge, optional page pool, and neighbor events.
- Exported tracepoint symbols include bridge FDB/MDB events when `CONFIG_BRIDGE` is enabled; neighbor events such as `neigh_update`, `neigh_timer_handler`, and `neigh_cleanup_and_release`; and common networking events such as `kfree_skb`, `napi_poll`, `tcp_send_reset`, `tcp_bad_csum`, `udp_fail_queue_rcv_skb`, and `sk_data_ready`.

## Control Flow

The file has no runtime control flow beyond static initialization and symbol export. Compilation of this translation unit expands trace event definitions from the included headers. Conditional blocks include and export bridge and page pool tracepoints only when the corresponding features are enabled.

## Dependencies

It depends on the kernel trace event framework and a broad set of networking headers that supply types used by tracepoint prototypes. Conditional dependencies include bridge trace events under `CONFIG_BRIDGE` and page-pool trace events under `CONFIG_PAGE_POOL`.

## Integration Points

Networking code emits these tracepoints through generated trace helpers such as `trace_neigh_update()` or `trace_napi_poll()`. Tracing tools, ftrace, perf, BPF programs, and GPL modules can subscribe to or reference the exported tracepoints. `neighbour.c` directly integrates with the neighbor tracepoints instantiated here.

## Risks

This file must remain the single definition point for the trace events it includes; duplicating `CREATE_TRACE_POINTS` for the same event headers would cause duplicate symbol definitions. Export changes affect observability and module compatibility. Conditional tracepoint exports must match the availability of their event headers and feature configs.

## Test/Build Signals

Build failures will surface quickly as duplicate tracepoint definitions, missing event headers, or missing types in trace prototypes. Runtime validation is mostly observability-oriented: tracefs should show the relevant networking events, and modules/BPF/tracing users should be able to attach to exported tracepoints enabled by the active kernel configuration.
