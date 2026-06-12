# Research: sources/linux/net/vmw_vsock/vsock_bpf.c

## Purpose
Adds BPF sockmap/sk_msg receive integration for vsock sockets by replacing a socket's protocol callbacks with a BPF-aware `recvmsg` path when a `sk_psock` is attached.

## Important APIs/Data Structures
The file maintains `vsock_bpf_prot`, a rebuilt copy of the base vsock `struct proto`, and `vsock_prot_saved`, the currently mirrored base proto. `vsock_bpf_update_proto()` switches a socket to or from the BPF proto. `vsock_bpf_recvmsg()` is the BPF-aware receive callback. `vsock_sk_has_data()` checks both the socket receive queue and psock ingress queues.

## Control Flow
On attach, `vsock_bpf_update_proto()` verifies the vsock transport exists and supports `read_skb`, rebuilds the BPF proto if the base proto changed, and calls `sock_replace_proto()`. The receive path gets the psock, locks the socket, and falls back to normal vsock receive when no BPF ingress data exists. Otherwise it drains `sk_msg_recvmsg()` and waits through `vsock_msg_wait_data()` when copied bytes are zero and blocking is allowed. Restore reinstalls the saved write-space callback and original proto.

## Dependencies
Depends on BPF sockmap/skmsg helpers, `sk_psock`, `sk_msg_recvmsg()`, waitqueue primitives, AF_VSOCK internals, and transport `read_skb` support. It calls `__vsock_connectible_recvmsg()` or `__vsock_dgram_recvmsg()` for normal fallback behavior.

## Integration Points
Initialized by `vsock_bpf_build_proto()` at vsock setup time. Runtime attach/detach is driven by sockmap infrastructure through `vsock_bpf_update_proto()`. The custom proto uses `sock_map_close`, `vsock_bpf_recvmsg`, and `sk_msg_is_readable`.

## Risks
Proto rebuilding is global and protected by spinlock plus acquire/release ordering; mistakes can publish partially updated function pointers. The receive path must release socket and psock references on every fallback/exit. Waiting on both transport and BPF queues can create subtle readiness bugs if shutdown or ingress queue checks diverge.

## Test/Build Signals
Requires BPF sockmap support and vsock transports with `read_skb`. Tests should cover attach/detach restore, stream/seqpacket/dgram fallback, blocking and nonblocking receive, shutdown during wait, and transport without `read_skb` returning `-EOPNOTSUPP`.
