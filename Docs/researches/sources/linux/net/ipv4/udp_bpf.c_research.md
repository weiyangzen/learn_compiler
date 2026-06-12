# Research: sources/linux/net/ipv4/udp_bpf.c

## Purpose
This file adapts UDP sockets for sockmap/skmsg BPF redirection. It builds alternate `struct proto` instances whose receive, close, readability, and ioctl callbacks are BPF-aware, then swaps sockets between the original UDP proto and the BPF proto when psock attachment changes.

## Important APIs/data structures
- `udp_bpf_update_proto()` is exported and is the main integration API used by the socket/BPF layer.
- `udp_bpf_prots[UDP_BPF_NUM_PROTS]` stores IPv4 and IPv6 replacement protocol tables.
- `udpv6_prot_saved` tracks the current IPv6 base proto because IPv6 UDP may rebuild independently of IPv4.
- `udp_bpf_recvmsg()` handles reads from psock ingress data before falling back to normal UDP receive.
- `udp_bpf_ioctl()` overrides `SIOCINQ` so queued BPF message bytes are reported with `sk_msg_first_len()`.

## Control flow
`udp_bpf_v4_build_proto()` runs as a `late_initcall` and clones `udp_prot` into the IPv4 BPF proto with BPF-specific callbacks. When `udp_bpf_update_proto(sk, psock, restore)` is called, restore mode writes back saved `sk_write_space` and original proto. Attach mode selects IPv4 or IPv6 replacement proto; IPv6 first calls `udp_bpf_check_v6_needs_rebuild()` to clone the current saved IPv6 proto under `udpv6_prot_lock`.

On receive, `udp_bpf_recvmsg()` returns normal UDP errors for `MSG_ERRQUEUE`, rejects zero-length copies, and obtains the psock. If no psock exists, it delegates to `sk_udp_recvmsg()`. If psock ingress has data, it uses `sk_msg_recvmsg()`. If no bytes are copied, it waits with `udp_msg_wait_data()` until either psock or UDP data appears, then retries psock data or falls back to normal UDP receive.

## Dependencies
The file depends on `linux/skmsg.h`, core socket APIs, `net/udp.h`, `net/inet_common.h`, and ioctl constants. IPv6 behavior is conditional on `CONFIG_IPV6`. It assumes normal UDP receive remains available through `udp_prot.recvmsg` or the saved IPv6 proto.

## Integration points
`udp_prot.psock_update_sk_prot` points at `udp_bpf_update_proto()` when BPF syscall support is enabled in `udp.c`. Sockmap uses the replacement proto to route close through `sock_map_close`, receive through BPF message queues, readability through `sk_msg_is_readable`, and `SIOCINQ` through skmsg accounting.

## Risks
The main risks are stale proto copies, concurrent IPv6 proto rebuilds, and inconsistent readiness semantics when UDP queues and psock queues both hold data. The wait path must not miss wakeups while toggling `SOCKWQ_ASYNC_WAITDATA`. `SIOCINQ` intentionally reports only ingress message data, so users comparing BPF and non-BPF sockets may observe different queue-size semantics.

## Test/build signals
This file is relevant when BPF sockmap/skmsg support is built. Build signals include successful resolution of `udp_bpf_update_proto` from `udp_prot`. Runtime signals include sockmap UDP receive tests, blocking and nonblocking `recvmsg`, `MSG_ERRQUEUE`, `SIOCINQ`, IPv6 UDP psock attach/detach, and restore behavior after psock removal.
