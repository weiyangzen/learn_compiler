# Research: sources/linux/include/net/sock.h

## Purpose
Defines the core kernel socket representation and the transport protocol interface shared by INET and other networking stacks. The header concentrates socket lifetime, locking, queues, memory accounting, timestamping, routing cache, wakeups, and default protocol-operation glue in one place.

## Important APIs/data structures
Key data structures are `socket_lock_t`, `struct sock_common`, `struct sock`, `struct proto`, `struct proto_accept_arg`, `struct socket_alloc`, `struct sockcm_cookie`, and `struct sock_skb_cb`. Important helpers include `sock_net()`, `sock_hold()`, `sock_put()`, `sk_add_node*()`, `sk_del_node*()`, `lock_sock()`, `lock_sock_fast()`, `release_sock()`, `sk_alloc()`, `sk_clone()`, `sk_free()`, `sock_init_data()`, `sk_receive_skb()`, `sock_queue_rcv_skb()`, `skb_set_owner_r()`, `skb_set_owner_w()`, `sk_dst_get()`, `sk_dst_set()`, `sock_recv_cmsgs()`, and `sock_tx_timestamp()`.

## Control flow
Callers allocate or initialize a `struct sock`, attach it to a `struct socket`, and route protocol-specific operations through `struct proto`. Receive-side softirq paths either process packets through `sk_backlog_rcv()` or queue them on the backlog while process context owns the socket lock. Send and receive memory are charged through forward allocation and per-protocol pressure accounting. Hash-table helpers add references when sockets become reachable and drop references when unhashed. Error, timestamp, poll, and async wake paths read socket state with `READ_ONCE()`/RCU barriers to coordinate with lockless networking paths.

## Dependencies
Depends on core kernel lists, timers, atomics, refcounting, wait queues, RCU, skbuffs, netdevice, dst routing, checksum helpers, memcg, security hooks, cgroups, timestamp UAPI, TCP state flags, and L3 master device helpers. It also exposes conditional hooks for IPv6, BPF, XFRM, PSP, memcg, busy poll, and lockdep/module ownership.

## Integration points
This header is the main contract between socket syscalls, protocol implementations, packet receive paths, memory control, BPF socket storage, reuseport, timestamping, network namespaces, routing cache, and poll/select wakeups. TCP, UDP, raw, UNIX, netlink, packet sockets, and protocol modules plug into `struct proto` and reuse the generic helpers for ownership, accounting, and callback dispatch.

## Risks
The layout of `struct sock_common` is shared with request and time-wait sockets, so field movement can break protocol casts and fast paths. Reference-count and hash-list helpers must stay paired or sockets can leak or be freed while visible. Locking rules differ between process context and bottom halves; using the wrong lock helper can deadlock or miss backlog processing. Memory accounting is advisory in places and relies on `READ_ONCE()`/`WRITE_ONCE()` pairings. Timestamp, wakeup, RCU user-data, and destination-cache paths are sensitive to races.

## Test/build signals
Strong build coverage comes from almost all networking protocols including this header. Runtime signals include socket lifecycle stress, TCP/UDP receive and send tests, poll/select wakeups, timestamp ancillary data, BPF sock hooks, reuseport groups, network namespace teardown, memcg pressure, and lockdep/KASAN/KCSAN coverage of socket locking and lifetime.
