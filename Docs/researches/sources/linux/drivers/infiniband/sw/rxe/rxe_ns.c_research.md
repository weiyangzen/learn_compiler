# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_ns.c

## Purpose
`rxe_ns.c` makes RXE network-namespace aware by storing one IPv4 and, when enabled, one IPv6 UDP tunnel socket pointer per `struct net`. It defers socket creation until the first RXE device in a namespace is initialized.

## Important APIs/Data Structures
- `struct rxe_ns_sock` holds RCU-protected `rxe_sk4` and `rxe_sk6` socket pointers.
- `rxe_namespace_init()` and `rxe_namespace_exit()` register/unregister `pernet_operations`.
- `rxe_ns_pernet_sk4()`, `rxe_ns_pernet_set_sk4()`, `rxe_ns_pernet_sk6()`, and `rxe_ns_pernet_set_sk6()` provide RCU-safe accessors.
- `rxe_ns_exit()` releases UDP tunnel sockets when a network namespace exits.

## Control Flow
Module initialization calls `register_pernet_subsys()`, allocating namespace storage for existing and future namespaces. `rxe_ns_init()` intentionally does nothing beyond allowing storage to exist. Socket creation happens later in `rxe_net_init()`, which stores socket pointers through the setter functions. Namespace teardown reads and clears any sockets under RCU and releases them through `udp_tunnel_sock_release()`.

## Dependencies
This file depends on Linux net namespace generic storage, RCU pointer access, UDP tunnel socket release, and socket definitions. It includes only `rxe_ns.h` from the RXE source subset.

## Integration Points
`rxe_net.c` uses these accessors to create, hold, reuse, and release per-namespace receive sockets. IPv6 route lookup in `rxe_net.c` also uses the namespace IPv6 socket for `ip6_dst_lookup_flow()`.

## Risks
The socket pointer lifetime crosses namespace teardown, RXE device teardown, and per-device refcounting. The setter calls `synchronize_rcu()`, which is important but may be expensive if called frequently. IPv6 behavior depends on `CONFIG_IPV6`, and the exit path must not release sockets twice if device teardown already cleared them.

## Test/Build Signals
Build with and without `CONFIG_IPV6` to verify conditional symbols. Runtime tests should create RXE devices in multiple network namespaces, delete devices independently, then remove namespaces while checking for socket leaks or use-after-free warnings.
