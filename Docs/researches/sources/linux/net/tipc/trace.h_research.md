# Research: sources/linux/net/tipc/trace.h

## Purpose

`trace.h` declares TIPC trace events and event classes for SKBs, SKB lists, sockets, links, nodes, finite-state-machine transitions, and L2 device events. It also declares dump helper APIs used to build trace payloads.

## Important APIs/Data Structures

- Buffer sizing constants include `SKB_LMIN`, `SKB_LMAX`, `LIST_LMIN`, `LIST_LMAX`, `SK_LMIN`, `SK_LMAX`, `LINK_LMIN`, `LINK_LMAX`, `NODE_LMIN`, and `NODE_LMAX`.
- Dump flags include `TIPC_DUMP_NONE`, queue-specific link flags, socket queue flags, and `TIPC_DUMP_ALL`.
- Symbol helpers `state_sym()`, `evt_sym()`, and `dev_evt_sym()` map internal state/event values to trace strings.
- External helpers include `tipc_skb_dump()`, `tipc_list_dump()`, `tipc_sk_dump()`, `tipc_link_dump()`, `tipc_node_dump()`, `tipc_sk_filtering()`, and `sysctl_tipc_sk_filter`.
- Event classes define reusable trace payloads for SKBs, lists, sockets, links, retransmit queues, nodes, FSM transitions, and L2 device events.

## Control Flow

Each `DEFINE_*` macro instantiates trace events from a reusable class. At trace time, `TP_fast_assign` fills dynamic arrays by calling the relevant dump helper, and `TP_printk` renders the stored buffer. Socket events use `DEFINE_EVENT_CONDITION()` with `tipc_sk_filtering()` so sysctl filtering can suppress unrelated socket events. The file ends with `TRACE_INCLUDE_PATH`, `TRACE_INCLUDE_FILE`, and `trace/define_trace.h` inclusion for Linux tracepoint generation.

## Dependencies

- Linux tracepoint infrastructure through `<linux/tracepoint.h>`.
- TIPC internals through `core.h`, `link.h`, `socket.h`, and `node.h`.
- Dump helper definitions are split across TIPC implementation files, notably `trace.c` for SKBs/lists and `socket.c` for sockets.

## Integration Points

- TIPC socket, link, node, protocol, and bearer code emits these trace events to expose runtime behavior.
- `sysctl_tipc_sk_filter` from `trace.c` and sysctl registration in `sysctl.c` provide trace filtering knobs.
- The tracepoint include pattern is consumed by the kernel build system to generate trace event code.

## Risks

- Trace events depend on helper functions being safe in the contexts where the tracepoint is emitted.
- Adding fields can enlarge dynamic trace buffers and increase overhead.
- Socket event filtering calls back into socket code, so it must tolerate null or transient socket state.
- Symbol tables for FSM values must remain aligned with the state/event encodings used by link and node code.

## Test/Build Signals

- Build validation includes successful tracepoint code generation and linking of all declared dump helpers.
- Runtime validation is enabling representative trace events such as `tipc_sk_sendmsg`, `tipc_link_fsm`, `tipc_node_create`, and `tipc_l2_device_event`.
- Socket filter sysctl changes should visibly affect only filtered socket trace events.
