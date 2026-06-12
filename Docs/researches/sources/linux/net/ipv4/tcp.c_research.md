# Research: sources/linux/net/ipv4/tcp.c

## Purpose

`tcp.c` is the central IPv4/IPv6-shared TCP socket implementation file for user-visible stream operations and core per-socket state management. It initializes TCP sockets, implements send and receive paths, handles poll/ioctl/splice/mmap/zerocopy operations, manages shutdown/close/disconnect transitions, exposes TCP socket options and `TCP_INFO`, parses inbound authentication options, and initializes global TCP memory/hash resources.

## Important APIs/Data Structures

- `tcp_init_sock()` initializes `struct tcp_sock`, `struct inet_connection_sock`, transmit timers, write/receive buffer defaults, congestion control, RTT/RTO state, retransmit/out-of-order trees, and zero-copy support flags.
- `tcp_sendmsg_locked()` and `tcp_sendmsg()` are the main stream transmit APIs. They append copied, zerocopy, splice-page, or devmem-backed data into write-queue skbs, update `tp->write_seq`, attach timestamps, and push frames according to corking/Nagle/autocorking state.
- `tcp_recvmsg_locked()` and `tcp_recvmsg()` are the main receive APIs. They walk `sk_receive_queue`, handle `MSG_PEEK`, urgent data, FIN, timestamps, `TCP_INQ`, devmem receive, and blocking/nonblocking wait rules.
- `tcp_zerocopy_receive()` supports `TCP_ZEROCOPY_RECEIVE` by mapping skb page fragments into a TCP VMA, with fallback copy handling for small or unaligned leftovers.
- `tcp_close()`, `__tcp_close()`, `tcp_disconnect()`, `tcp_done()`, and `tcp_abort()` drive socket teardown, active resets, orphan accounting, FIN/TIME_WAIT behavior, and forced-close paths.
- `do_tcp_setsockopt()` and `do_tcp_getsockopt()` implement most `SOL_TCP` socket options, including congestion control, ULP, repair, cork/nodelay/quickack, keepalive tuning, Fast Open, timestamps, AO/MD5 hooks, zerocopy receive, and RTO/delayed-ACK bounds.
- `tcp_get_info()` fills `struct tcp_info` from `struct tcp_sock`/`struct inet_connection_sock`, including state, RTT, pacing, congestion-control, ECN, retransmission, delivery-rate, byte, and chrono statistics.
- Authentication helpers include `tcp_do_parse_auth_options()`, `tcp_inbound_hash()`, MD5 hashing helpers under `CONFIG_TCP_MD5SIG`, and TCP-AO dispatch under `CONFIG_TCP_AO`.
- Global state includes `tcp_sockets_allocated`, `tcp_memory_pressure`, orphan timer/cache state, `tcp_tx_delay_enabled`, `thash_entries`, and TCP hash/cache initialization in `tcp_init()`.

## Control Flow

Socket creation enters `tcp_init_sock()`, which sets baseline TCP sequence, RTT, memory, congestion-control, and queue state before protocol-specific connect/listen paths take over. Poll and ioctl calls are mostly read-side observers: `tcp_poll()` inspects socket state, shutdown flags, receive readiness, write-space readiness, urgent data, and error queues; `tcp_ioctl()` reports in-queue/out-queue counts and at-mark status.

On transmit, `tcp_sendmsg()` takes the socket lock and calls `tcp_sendmsg_locked()`. The locked path parses control messages, configures zerocopy or splice behavior, handles Fast Open/deferred connect, waits for connection establishment and memory, allocates or extends tail skbs, copies or attaches payload, advances `write_seq`/skb sequence metadata, and finally calls `tcp_push()` to honor `MSG_MORE`, corking, Nagle, and autocorking. Error exits remove empty skbs, release zerocopy/devmem references, and wake edge-triggered waiters when needed.

On receive, `tcp_recvmsg()` optionally busy-polls, locks the socket, and delegates to `tcp_recvmsg_locked()`. The locked path chooses the normal receive queue, urgent-data receive, or repair send-queue peek path; then it iterates skbs from `copied_seq` or a peek sequence, copies readable payload or emits devmem control messages, handles urgent holes and FIN, updates receive-space accounting, consumes skbs when not peeking, and sleeps via `sk_wait_data()` only when the target low-water mark has not been met.

Close and disconnect paths are state-machine heavy. `__tcp_close()` drains unread receive data, sends RST when required by unread data or zero linger, otherwise sends FIN if the state transition allows it, waits for close, orphans the socket, handles FIN_WAIT2 linger/timewait policy, and finally destroys or reprieves the socket. `tcp_disconnect()` forcibly resets protocol state for socket reuse, purging receive/write/retransmit/out-of-order queues and reinitializing congestion, ECN, Fast Open, repair, and sequence fields.

Socket-option control flow splits options that can be handled locklessly from options that require `sockopt_lock_sock()`. AO and MD5 options dispatch through address-family callbacks. Getsockopt similarly returns simple integer state directly but has special branches for structured outputs such as `TCP_INFO`, `TCP_CC_INFO`, saved SYN data, `TCP_ZEROCOPY_RECEIVE`, AO key dumps, and AO repair data.

## Dependencies

This file depends on core socket, skb, memory-accounting, timer, crypto MD5, BPF/cgroup, busy-poll, timestamping, splice, mmap, xarray, devmem, MPTCP, PSP, XFRM, and tracepoint infrastructure. It uses many TCP helpers declared in `net/tcp.h`, address-family callbacks through `tp->af_specific` and `icsk->icsk_af_ops`, congestion-control operations through `icsk->icsk_ca_ops`, and namespace sysctls under `sock_net(sk)->ipv4`.

## Integration Points

`tcp.c` is reached from protocol operations registered by the TCP stack: socket send/receive, poll, ioctl, close, disconnect, getsockopt, and setsockopt all land here. It integrates with TCP output through `__tcp_push_pending_frames()`, `tcp_push_one()`, `tcp_send_fin()`, and active reset helpers; with TCP input through receive queue cleanup, ACK scheduling, timestamp extraction, and authentication validation; with congestion control through `tcp_assign_congestion_control()`, `tcp_set_congestion_control()`, and `TCP_CC_INFO`; and with TCP-AO/MD5 through option parsing and inbound hash verification.

Global initialization in `tcp_init()` sets up TCP hash tables, bind bucket caches, memory limits, orphan timers, and structure layout assertions that other TCP files rely on. The file also exports several helpers, including `tcp_sendmsg`, `tcp_close`, `tcp_disconnect`, `tcp_get_info`, `tcp_abort`, cork/nodelay/quickack setters, and receive/read helpers for use by other kernel networking components.

## Risks

The highest risks are around socket locking, RCU lifetime, and sequence accounting. Send and receive paths update skb queues, `write_seq`, `copied_seq`, memory counters, and zerocopy references under tight assumptions; missed cleanup can leak pages, userspace tokens, devmem bindings, or socket memory. Teardown paths must preserve TCP state semantics while avoiding races with softirq/backlog processing. Socket options expose user-controlled structured data and must keep strict length, capability, state, and reserved-field validation.

Performance-sensitive fields in `struct tcp_sock` are protected by `tcp_struct_check()` cacheline assertions, so layout changes outside this file can break build-time assumptions. Authentication option parsing must reject malformed or duplicate MD5/AO options consistently because `tcp_inbound_hash()` decides whether unsigned, MD5-signed, or AO-signed packets are accepted. Zerocopy receive is also sensitive to VMA validation, partial mapping rollback, timestamp cmsg finalization, and fallback copy length handling.

## Test/Build Signals

Build signals include successful compilation under combinations of `CONFIG_TCP_AO`, `CONFIG_TCP_MD5SIG`, `CONFIG_MMU`, `CONFIG_IPV6`, `CONFIG_SKB_DECRYPTED`, `CONFIG_TLS_DEVICE`, BPF, and devmem options. `BUILD_BUG_ON()` checks in `tcp_init()` validate skb control-block size and minimum MSS/option-space assumptions, while `CACHELINE_ASSERT_GROUP_MEMBER()` checks validate `struct tcp_sock` layout.

Runtime signals include TCP send/receive, poll, splice, close, abort, repair, Fast Open, keepalive, cork/nodelay/quickack, timestamp, zerocopy receive, devmem receive, `TCP_INFO`, congestion-control selection, AO/MD5-authenticated traffic, and namespace TCP initialization tests. Useful regression coverage would exercise blocking and nonblocking send/receive, `MSG_PEEK`, urgent data, FIN/RST close cases, memory pressure, edge-triggered write wakeups, and malformed authentication options.
