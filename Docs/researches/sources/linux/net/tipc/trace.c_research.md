# Research: sources/linux/net/tipc/trace.c

## Purpose

`trace.c` instantiates TIPC tracepoints and implements formatting helpers for SKBs and SKB queues. It also defines the socket trace filter sysctl storage.

## Important APIs/Data Structures

- `CREATE_TRACE_POINTS` causes tracepoint definitions from `trace.h` to be emitted in this translation unit.
- `sysctl_tipc_sk_filter[5]` stores the socket filter tuple `(portid, socket type, name type, lower, upper)`.
- `tipc_skb_dump()` formats TIPC message header fields and, optionally, kernel SKB metadata and TIPC skb control block fields.
- `tipc_list_dump()` formats an SKB queue, showing either head/tail or the first and last five entries.

## Control Flow

Tracepoints declared in `trace.h` call `tipc_skb_dump()` and `tipc_list_dump()` through dynamic trace event buffers. `tipc_skb_dump()` emits common message fields, then adds link-protocol-specific details or socket-message fields depending on `msg_user()` and `msg_type()`. With the `more` flag, it appends SKB length, device, clone, timestamp, fragment, and TIPC control-block data.

`tipc_list_dump()` first records queue length. In compact mode it dumps only the head and tail SKBs. In extended mode it walks the queue and emits entries one through five and the last five, inserting an ellipsis in the middle.

## Dependencies

- `trace.h` provides tracepoint declarations, buffer sizing constants, and helper prototypes.
- TIPC message helpers such as `buf_msg()`, `msg_user()`, `msg_type()`, and `TIPC_SKB_CB()` are used to decode SKBs.
- Kernel SKB, timestamp, queue, and tracepoint infrastructure provide formatting inputs and storage.

## Integration Points

- `sysctl.c` exposes `sysctl_tipc_sk_filter` as `/proc/sys/net/tipc/sk_filter`.
- `socket.c`, link code, node code, and other TIPC files emit the tracepoints declared in `trace.h`.
- `trace.h` references `tipc_skb_dump()` and `tipc_list_dump()` to populate trace event payloads.

## Risks

- Dump helpers write into fixed-size dynamic buffers; newly added fields must preserve bounds through `scnprintf()`.
- Message decoding assumes the SKB contains a valid TIPC header.
- Extended queue dumps can still be expensive on hot paths when tracing is enabled.
- Trace filter semantics depend on `sysctl_tipc_sk_filter` and `tipc_sk_filtering()` in `socket.c`.

## Test/Build Signals

- Build signals include successful tracepoint generation with `CREATE_TRACE_POINTS`.
- Runtime validation is enabling TIPC trace events and confirming formatted message, queue, and socket data appear.
- Changing `/proc/sys/net/tipc/sk_filter` should narrow socket trace events while SKB/list trace events remain format-compatible.
