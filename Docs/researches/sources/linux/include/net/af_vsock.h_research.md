# Research: sources/linux/include/net/af_vsock.h

## Purpose

This header defines the in-kernel AF_VSOCK core contract for VMware-style virtual sockets. It exposes the `vsock_sock` extension of `struct sock`, the transport callback table used by backend implementations, global socket lookup tables, namespace-mode helpers, receive helpers, tap hooks, and optional BPF integration points.

## Important APIs/Data Structures

`struct vsock_sock` embeds `struct sock` first and stores transport selection, local and remote `sockaddr_vm`, bind/connected table links, trust and credential metadata, stream connection state, delayed works for connect/pending/close, shutdown state, buffer sizing, and a transport-private pointer. `struct vsock_transport` is the backend vtable: lifecycle, connection, datagram, stream, seqpacket, notification, shutdown, CID routing, `read_skb`, and zero-copy authorization callbacks. Public helpers include `vsock_core_register`, `vsock_core_unregister`, `vsock_assign_transport`, socket table lookup and removal helpers, pending/accept queue helpers, tap registration, and shared recvmsg entry points.

## Control Flow

Socket creation initializes a `vsock_sock`, then `vsock_assign_transport` associates it with a registered transport according to transport features and addressing. Bound sockets enter `vsock_bind_table`; connected sockets enter `vsock_connected_table`; connection setup uses the listener's pending and accept lists. Data operations dispatch through `vsock_transport` callbacks, while notification callbacks bracket blocking, dequeue, enqueue, polling, buffer-size changes, and low-water updates. Namespace reachability is checked by `vsock_net_check_mode`, which allows same-namespace traffic and otherwise requires both namespaces to be global mode.

## Dependencies

The header depends on Linux sockets, workqueues, VM socket UAPI definitions, `vsock_addr.h`, and per-netns vsock state from `net/netns/vsock.h`. It relies on list heads, spinlocks, delayed work, socket locking, BPF socket plumbing under `CONFIG_BPF_SYSCALL`, and net namespace helpers.

## Integration Points

Transport drivers implement `struct vsock_transport` and register with feature flags such as H2G, G2H, DGRAM, and LOCAL. AF_VSOCK core code uses the bind/connected tables and namespace mode helpers. Taps can observe delivered packets through `vsock_add_tap` and `vsock_deliver_tap`. BPF can update protocol behavior through `vsock_bpf_update_proto` when enabled.

## Risks

The header documents mixed locking assumptions: table helpers require `vsock_table_lock`, buffer fields require `lock_sock`, and several fields are intentionally immutable after create/destruct because they can be read without the socket lock. Transport callbacks must agree on semantics for flow control, notifications, shutdown, CID routing, and zero-copy eligibility. Namespace mode locking through `try_cmpxchg` must remain consistent because child namespace mode becomes sticky once set.

## Test/Build Signals

Build signals include AF_VSOCK core and transport driver compilation, BPF-enabled and BPF-disabled configurations, and namespace-mode builds. Runtime signals include bind/connect/accept/close behavior, datagram and stream data/space polling, seqpacket operation, SIOCOUTQ, tap delivery, zero-copy gating, and cross-namespace reachability checks.
