# Research: sources/linux/include/trace/events/sock.h

## Purpose
This header defines socket-level tracepoints for receive queue pressure, socket memory limit failures, INET state transitions, error reports, data-ready callbacks, and send/receive message lengths.

## Important APIs/data structures
Generated APIs include `trace_sock_rcvqueue_full`, `trace_sock_exceed_buf_limit`, `trace_inet_sock_set_state`, `trace_inet_sk_error_report`, `trace_sk_data_ready`, `trace_sock_send_length`, and `trace_sock_recv_length`. It exports symbolic maps for address families (`AF_INET`, `AF_INET6`), protocols (`IPPROTO_TCP`, `IPPROTO_SCTP`, `IPPROTO_MPTCP`), TCP states, and socket memory kinds (`SK_MEM_SEND`, `SK_MEM_RECV`).

Important fields include receive memory allocation, SKB truesize, receive buffer limit, protocol memory thresholds, allocated socket memory, write memory allocation/queueing, local/remote ports, IPv4/IPv6 addresses, old/new TCP state, socket error, return IP, return length/error, and message flags.

## Control flow
Networking code emits these events when queueing fails due to receive buffer pressure, protocol memory accounting exceeds limits, INET sockets change state, socket errors are reported, socket data-ready callbacks fire, and send/receive message operations return. Address fields are copied at the tracepoint using `inet_sk()` and `TP_STORE_ADDRS()`.

## Dependencies
The header includes `<net/sock.h>`, `<net/ipv6.h>`, `<linux/tracepoint.h>`, `<linux/ipv6.h>`, `<linux/tcp.h>`, and `<trace/events/net_probe_common.h>`. It depends on socket memory helpers, TCP state constants, protocol constants, and message flag definitions.

## Integration points
These events integrate with the network stack, TCP/SCTP/MPTCP state analysis, socket memory debugging, ftrace/perf/BPF, and latency tooling. `inet_sock_set_state` is a key event for reconstructing connection lifecycles.

## Risks
High-frequency socket events can be expensive when enabled. Pointer, address, port, and callback symbol data may be sensitive. The protocol map is intentionally limited to protocols traced by `inet_sock_set_state`; unsupported values may print numerically or poorly.

## Test/build signals
Build signals include generated socket tracepoints and successful use of `TP_STORE_ADDRS`. Runtime signals include state transitions with correct address/port pairs, memory pressure events under constrained buffer settings, and send/receive length events whose error/length calculation respects `MSG_PEEK`.
