# Research: sources/linux/net/ipv4/tcp_ipv4.c

## Purpose

`tcp_ipv4.c` provides the IPv4-specific TCP protocol glue for active opens, passive opens, ICMP error handling, reset/ACK generation outside a full socket context, packet receive dispatch, proc/BPF socket iteration, and per-network-namespace TCP socket initialization. It connects the address-family independent TCP core to IPv4 routing, IPv4 checksums, IPv4 request sockets, IPv4 TIME-WAIT handling, and the exported `tcp_prot` protocol operations table.

## Important APIs and Data Structures

- `struct inet_hashinfo tcp_hashinfo` is the global TCP hash table backing listener, established, and time-wait lookup unless a network namespace has its own child ehash.
- `tcp_v4_connect()` implements IPv4 active open and wires route lookup, source address selection, bind hash insertion, sequence/timestamp secret generation, Fast Open defer logic, and `tcp_connect()`.
- `tcp_v4_rcv()` is the IPv4 TCP receive entry point. It validates header shape and checksum setup, performs socket/request/TIME-WAIT lookup, applies XFRM, TCP-AO/MD5/hash filters, then dispatches to `tcp_v4_do_rcv()`, `tcp_check_req()`, `tcp_child_process()`, or TIME-WAIT processing.
- `tcp_v4_do_rcv()` handles already selected sockets. It fast-paths `TCP_ESTABLISHED`, handles listen sockets and syncookies, checks full checksums on non-established paths, and invokes `tcp_rcv_state_process()`.
- `tcp_request_sock_ops` and `tcp_request_sock_ipv4_ops` define IPv4 request-socket behavior: ACK/RST senders, option cleanup, routing, sequence/timestamp generation, SYN-ACK creation, MD5/AO hooks, and syncookie hooks.
- `ipv4_specific` is the IPv4 `inet_connection_sock_af_ops` table used by TCP sockets for transmit, route rebuild, request handling, child creation, PMTU updates, and IP socket options.
- `tcp_prot` is the exported `struct proto` for TCP, tying sockets to TCP close/connect/accept/send/receive/options/hash/memory/backlog callbacks.
- Optional TCP-MD5 support is represented by `tcp_md5sig_info`, `tcp_md5sig_key`, `tcp_md5_needed`, and helpers such as `tcp_md5_do_add()`, `tcp_md5_do_del()`, `tcp_v4_md5_hash_skb()`, and `tcp_v4_parse_md5_keys()`.
- Proc and BPF iteration use `struct tcp_iter_state`, `struct tcp_seq_afinfo`, `struct bpf_tcp_iter_state`, and the `tcp4_seq_ops` / `bpf_iter_tcp_seq_ops` seq-operation tables.

## Control Flow

Active open begins in `tcp_v4_pre_connect()` and `tcp_v4_connect()`. The connect path validates `sockaddr_in`, resolves source-route options, performs `ip_route_connect()`, rejects broadcast/multicast routes, updates the bound source address when needed, sets `TCP_SYN_SENT`, enters the bind/connect hash via `inet_hash_connect()`, refreshes route ports, installs route capabilities, seeds sequence and timestamp offsets, handles deferred Fast Open, and finally calls `tcp_connect()`. On failure it closes the socket, resets selected address/route state, and releases the route.

Inbound ICMP errors enter `tcp_v4_err()`. The function looks up the established/request socket, ignores TIME-WAIT except for AO accounting, validates sequence coverage, handles PMTU `ICMP_FRAG_NEEDED` through `tcp_v4_mtu_reduced()` or a deferred release callback, maps hard/soft errors, supports RTO backoff revert for selected unreachable errors, and reports or stores errors depending on socket state and `RECVERR`.

RST and bare ACK generation are deliberately socket-light. `tcp_v4_send_reset()` builds an IPv4 TCP reset from the triggering packet, optionally signs it with TCP-AO or TCP-MD5, optionally adds an MPTCP reset option, computes the pseudo-header checksum, uses the per-CPU raw control socket `ipv4_tcp_sk`, and sends through `ip_send_unicast_reply()`. `tcp_v4_send_ack()` follows the same control-socket pattern for SYN-RECV and TIME-WAIT ACKs. `tcp_v4_timewait_ack()` and `tcp_v4_reqsk_send_ack()` select AO/MD5 keys and call `tcp_v4_send_ack()`.

Passive open enters `tcp_v4_conn_request()` for SYNs and delegates most policy to `tcp_conn_request()`. `tcp_v4_send_synack()` routes request sockets, builds a SYN-ACK, applies reflected TOS/ECN decisions, checks BPF congestion-control ECN needs, computes the IPv4 TCP checksum, and sends the packet. Once the third handshake packet arrives, `tcp_check_req()` in `tcp_minisocks.c` calls `tcp_v4_syn_recv_sock()` through `icsk_af_ops`. The IPv4 child setup clones the open request, installs GSO type and RX dst, adopts saved IP options, routes the child, initializes congestion control and MSS, copies MD5/AO material when needed, inherits the listener port, enters the established hash, and transfers SYN metadata.

Main receive flow in `tcp_v4_rcv()` first rejects non-host packets, counts input segments, validates TCP header length, initializes checksum verification, then performs `__inet_lookup_skb()`. For `TCP_NEW_SYN_RECV` request sockets it validates policy/hash/checksum, may migrate reuseport ownership, filters the packet, fills TCP skb control block fields, and calls `tcp_check_req()`. For normal sockets it applies min-TTL, XFRM, inbound hash/auth, netfilter reset, socket filter, and then either processes a listener directly, locks an established socket and calls `tcp_v4_do_rcv()`, or appends to backlog with `tcp_add_backlog()`. TIME-WAIT sockets are passed to `tcp_timewait_state_process()` and may produce ACK, RST, success, or a new SYN that is rerouted to a listener.

Socket lifecycle is split between `tcp_v4_init_sock()` and `tcp_v4_destroy_sock()`. Initialization calls generic `tcp_init_sock()`, assigns IPv4 af-ops, and installs auth-specific destructors when enabled. Destruction releases user frags, timers, congestion control, ULP state, write queues, Fast Open state, out-of-order queues, bind buckets, saved SYN data, and socket allocation accounting.

Proc and BPF iteration scan listener and established hash tables in two phases. Proc formatting emits `/proc/net/tcp` rows through `tcp4_seq_show()`. BPF iteration batches socket references so the bucket lock can be released while BPF programs run, with cookie-based resume logic if a batch is too small.

Initialization in `tcp_v4_init()` creates one raw IPv4 TCP control socket per possible CPU, sets PMTU discovery to force DF and zero IPID for generated RST/ACK replies, registers per-net TCP socket operations, and optionally registers the BPF TCP iterator.

## Dependencies

This file depends on IPv4 routing and output (`ip_route_connect()`, `ip_route_newports()`, `ip_send_unicast_reply()`, `ip_build_and_send_pkt()`), generic TCP core state machines (`tcp_connect()`, `tcp_rcv_established()`, `tcp_rcv_state_process()`, timers, congestion control, Fast Open), inet hash/request/timewait infrastructure, XFRM policy checks, socket filters, RPS/NAPI metadata, net namespace sysctls, TCP-AO and TCP-MD5 optional code, MPTCP reset option generation, PSP policy hooks, procfs, BPF iterators, and crypto MD5 helpers.

## Integration Points

- Registered as the TCP protocol implementation through exported `tcp_prot`.
- Supplies IPv4 af-ops through `ipv4_specific` and request-socket ops through `tcp_request_sock_ops` / `tcp_request_sock_ipv4_ops`.
- Receives packets from the IPv4 protocol table through `tcp_v4_rcv()` and handles IPv4 ICMP errors through `tcp_v4_err()`.
- Used by listen/accept paths to create IPv4 child sockets and by TIME-WAIT code to reuse or respond to sockets.
- Exposes `/proc/net/tcp` via `tcp4_proc_init()` when procfs is enabled.
- Registers the `tcp` BPF iterator target when BPF syscall and procfs support are enabled.
- Cooperates with `tcp_metrics.c` by calling `tcp_update_metrics()` when entering TIME-WAIT.

## Risks

- Receive-side correctness is highly sensitive to reference counting around request sockets, listener migration, TIME-WAIT sockets, and established sockets. Incorrect `sock_put()`, `reqsk_put()`, or lock sequencing can create leaks or use-after-free bugs.
- Auth paths are subtle: TCP-AO and TCP-MD5 must not sign or accept resets/ACKs with the wrong key, L3 index, sequence extension, or address tuple.
- `tcp_v4_rcv()` mutates skb control blocks and restores them around request-socket retries; missed restore paths can break later lookup or policy checks.
- `tcp_add_backlog()` coalesces packets under exact TCP option, flag, DS field, PSP metadata, and sequence constraints. Relaxing these checks could merge semantically distinct segments.
- PMTU and ICMP handling must avoid applying spoofed or out-of-window ICMP errors while still reacting quickly to valid fragmentation-needed messages.
- Per-net hashinfo fallback and exit batching require careful synchronization with TIME-WAIT purge and namespace teardown.

## Test and Build Signals

- Compile coverage depends on many configuration combinations: `CONFIG_TCP_MD5SIG`, `CONFIG_TCP_AO`, `CONFIG_SYN_COOKIES`, `CONFIG_PROC_FS`, `CONFIG_BPF_SYSCALL`, `CONFIG_IPV6`, `CONFIG_SMC`, `CONFIG_PAGE_POOL`, and PSP support.
- Useful runtime signals include IPv4 connect/listen/accept smoke tests, syncookie overflow tests, Fast Open tests, PMTU/ICMP fragmentation-needed tests, TIME-WAIT reuse tests, TCP-MD5/TCP-AO signed connection tests, `/proc/net/tcp` reads, and BPF iterator programs targeting `tcp`.
- Kernel counters referenced here, such as `TCP_MIB_INSEGS`, `TCP_MIB_CSUMERRORS`, `LINUX_MIB_OUTOFWINDOWICMPS`, `LINUX_MIB_TCPBACKLOGDROP`, `LINUX_MIB_LISTENOVERFLOWS`, and `TCP_MIB_OUTRSTS`, are important diagnostics when validating behavior.
