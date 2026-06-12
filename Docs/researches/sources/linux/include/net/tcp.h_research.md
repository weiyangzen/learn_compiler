# Research: sources/linux/include/net/tcp.h

## Purpose
Defines the TCP stack's public internal contract: constants, option formats, state-machine entry points, send/receive queue helpers, timers, congestion-control API, authentication support, syncookies, fast open, offload, BPF hooks, ULP hooks, and assorted inline fast-path helpers.

## Important APIs/data structures
Major data structures include `struct tcp_splice_state`, `struct bpf_tcp_req_attrs`, `struct tcp_skb_cb`, `struct ack_sample`, `struct rate_sample`, `struct tcp_congestion_ops`, MD5/AO key and pseudo-header structures, `struct tcp_fastopen_request`, `struct tcp_fastopen_context`, `struct tcp_seq_afinfo`, `struct tcp_iter_state`, `struct tcp_sock_af_ops`, `struct tcp_request_sock_ops`, `struct tcp_key`, `struct tcp_plb_state`, and `struct tcp_ulp_ops`. Important APIs cover receive/transmit (`tcp_v4_rcv()`, `tcp_sendmsg()`, `tcp_recvmsg()`, `tcp_rcv_state_process()`), connection setup (`tcp_v4_connect()`, `tcp_conn_request()`, `tcp_check_req()`, `tcp_make_synack()`), output/retransmission (`tcp_push_pending_frames()`, `tcp_retransmit_skb()`), timers, congestion-control registration, MD5/AO lookup and hashing, fast open, GRO/GSO, proc iteration, BPF sockops, and ULP registration.

## Control flow
Incoming packets enter IPv4/IPv6 TCP receive functions, parse options and authentication, then route through listen, request, established, time-wait, or child-socket processing. Send paths enqueue skbs on the write queue, track them in the retransmit tree after transmission, arm RTO/probe/pacing timers, and free memory through TCP-specific skb accounting. ACK processing updates SACK/loss state, RTT/rate samples, congestion state, receive windows, and optional BPF callbacks. Handshake paths may use syncookies, Fast Open, AO/MD5 authentication, and address-family operation tables.

## Dependencies
Depends on core socket and inet connection headers, request/timewait/hash tables, checksum, secure sequence generation, MPTCP, XFRM, TCP-AO, ECN, BPF cgroup hooks, siphash, memcg, seq_file, skbuffs, and many TCP UAPI definitions.

## Integration points
This is the main integration header for IPv4/IPv6 TCP, congestion-control modules, TCP authentication, Fast Open, syncookies, GRO/GSO offload, `/proc` socket iteration, BPF sockops and sockmap integration, TLS/device clean-acked hooks, MPTCP checks, SMC static keys, and TCP upper-layer protocols.

## Risks
Many helpers encode wire-protocol invariants: sequence comparisons, PAWS, RTO bounds, receive-window scaling, SACK accounting, and ECN/AccECN state. `TCP_SKB_CB` overlays `skb->cb[]`, so size/layout changes can break packet metadata users. Congestion-control callbacks must provide required methods and obey state transitions. Authentication code has static-key, RCU, and per-address-family lookup subtleties. Queue helpers must preserve write-queue, retransmit-tree, memory-accounting, and timer invariants.

## Test/build signals
Build coverage spans most networking configurations, especially IPv4, IPv6, TCP_AO, TCP_MD5SIG, SYN_COOKIES, BPF, MPTCP, SMC, TLS device, GRO/GSO, and procfs. Runtime signals include TCP selftests, packetdrill-style handshake/option tests, congestion-control module tests, syncookie and Fast Open coverage, authentication success/failure, retransmission/loss recovery, BPF sockops tests, and lockdep/KASAN/KCSAN stress of queue and timer lifetimes.
