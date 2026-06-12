# Research: sources/linux/net/core/sock.c

## Purpose

`sock.c` is the generic socket core for Linux networking. It provides common helpers used by protocol families for socket allocation, cloning, destruction, locking, backlog processing, socket option handling, timestamp state, buffer accounting, protocol registration, default `proto_ops` stubs, and generic ioctl dispatch. Protocol implementations plug in through `struct proto`, `struct proto_ops`, socket callbacks, and optional per-protocol memory accounting hooks.

## Important APIs/Data Structures

Important exported APIs include `sk_alloc`, `sk_clone`, `sk_free`, `sock_init_data_uid`, `sock_init_data`, `lock_sock_nested`, `release_sock`, `__lock_sock_fast`, `sk_setsockopt`, `sk_getsockopt`, `sock_setsockopt`, `sock_common_getsockopt`, `sock_common_setsockopt`, `sock_common_recvmsg`, `sk_common_release`, `proto_register`, `proto_unregister`, `sock_load_diag_module`, `sk_ioctl`, and many buffer helpers such as `skb_set_owner_w`, `sock_wfree`, `sock_rfree`, `sock_alloc_send_pskb`, `sock_kmalloc`, and `sock_kfree_s`.

Core structures are not defined here, but the file manipulates `struct sock`, `struct socket`, `struct proto`, `struct sk_buff`, `struct dst_entry`, `struct net`, and per-protocol memory fields. It also owns the global protocol list via `proto_list_mutex` and `proto_list`, address-family lock class keys, socket memory sysctls (`sysctl_wmem_max`, `sysctl_rmem_max`), and static keys including `memalloc_socks_key` and `net_high_order_alloc_disable_key`.

## Control Flow

Socket lifetime starts with `sk_alloc`, which allocates protocol-sized storage through `sk_prot_alloc`, initializes namespace tracking, cgroup/memcg accounting, lock classes, and write-memory bias. Protocol setup then calls `sock_init_data_uid` to initialize queues, callbacks, timers, timeouts, buffer sizes, and reference counts.

Accepted or derived sockets go through `sk_clone`, which raw-copies the parent except non-copy regions, reinitializes queues, locks, refcounts, routing caches, filters, BPF storage, cgroups, and timestamp accounting. Teardown flows through `sk_free`; once write-memory references drain, `__sk_free` either broadcasts a destroy event to sock_diag listeners or calls `sk_destruct`. `sk_destruct` detaches reuseport state when present, then frees filters, timestamps, BPF storage, credentials, namespace references, and protocol storage.

Socket options are split between lockless cases and locked cases in `sk_setsockopt`. Lockless cases cover options such as priority, busy poll, pacing rate, TX rehash, peek offset, timeouts, and devmem. Locked cases cover flags, buffer sizing, timestamping, filters, reuseport BPF, credentials/security passing, marks, zerocopy, TXTIME, bind-to-ifindex, and reserved memory. `sk_getsockopt` mirrors these values and handles copy-out details.

Socket locking uses a spinlock-backed owner model. `lock_sock_nested` waits while a socket is user-owned, `release_sock` drains the backlog via `__release_sock`, calls protocol release callbacks, clears ownership, and wakes waiters. `__lock_sock_fast` offers a fast path that returns with the spinlock held when uncontended.

## Dependencies

The file depends on broad networking, memory, BPF, timestamp, namespace, cgroup, security, xfrm, busy-poll, and protocol headers. Within this work item it integrates directly with `sock_diag.c` for destroy notifications, `sock_reuseport.c` for reuseport detach/update, `sock_map.c` through protocol callback replacement paths, `stream.c` via stream memory and wait semantics, and `utils.c` through checksum/address utilities used elsewhere in the networking core.

## Integration Points

Protocol families register with `proto_register`, which can create socket/request/timewait slabs and publishes the protocol in `/proc/net/protocols` when procfs support is enabled. `sock_load_diag_module` is used by sock_diag netlink handling to request family-specific diagnostic modules. Socket filters and reuseport BPF attach through `sk_setsockopt`. Timestamp options update global timestamp enablement. Cgroup and memcg hooks are called at allocation, clone, receive-file, memory-charge, and free time.

## Risks

The main risks are lifetime and concurrency bugs. `sk_wmem_alloc` is used both for memory accounting and deferred destruction, so missed destructor calls or wrong skb ownership can leak or prematurely free sockets. `sock_copy` relies on exact `struct sock` copy boundaries. Setsockopt paths must preserve capability checks, BPF-context locking exceptions, and old/new time ABI behavior. Backlog processing runs while dropping and reacquiring the socket spinlock, so callback reentrancy and protocol release callbacks need care. Memory-pressure logic spans protocol global limits and memcg limits, making regression risk high around send/receive accounting.

## Test/Build Signals

Build coverage is influenced by config guards such as `CONFIG_INET`, `CONFIG_IPV6`, `CONFIG_BPF_SYSCALL`, `CONFIG_PROC_FS`, `CONFIG_NET_RX_BUSY_POLL`, `CONFIG_PAGE_POOL`, `CONFIG_SECURITY_NETWORK`, and `CONFIG_MEMCG`. Runtime signals include exported symbols used by protocol modules, `/proc/net/protocols` output, socket option ABI behavior, sock_diag destroy listener behavior, cacheline assertions in `sock_struct_check`, and tracepoints such as `trace_sock_exceed_buf_limit` and `trace_sk_data_ready`.
