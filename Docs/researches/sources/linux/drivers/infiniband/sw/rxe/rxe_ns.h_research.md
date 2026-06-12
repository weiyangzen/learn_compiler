# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_ns.h

## Purpose
`rxe_ns.h` declares RXE network namespace accessors for per-netns UDP tunnel sockets and namespace subsystem lifecycle. It also provides no-op IPv6 accessors when IPv6 support is not compiled.

## Important APIs/Data Structures
- `rxe_ns_pernet_sk4()` and `rxe_ns_pernet_set_sk4()` retrieve and publish IPv4 RXE UDP tunnel sockets.
- `rxe_ns_pernet_sk6()` and `rxe_ns_pernet_set_sk6()` do the same for IPv6, or return/do nothing under `CONFIG_IPV6=n`.
- `rxe_namespace_init()` and `rxe_namespace_exit()` manage pernet subsystem registration.

## Control Flow
RXE module initialization registers namespace storage. Networking setup calls the getters to determine whether a tunnel socket already exists for a namespace, and calls setters after creating or releasing sockets. IPv6 callers can be written unconditionally because this header supplies fallback stubs.

## Dependencies
The API is built around `struct net` and `struct sock`. It relies on the implementation in `rxe_ns.c` for RCU-safe storage and teardown.

## Integration Points
The main integration is `rxe_net.c`, which uses these functions for receive socket sharing and IPv6 route lookup. Module setup code uses the namespace lifecycle functions before networking initialization.

## Risks
The header's conditional IPv6 stubs mean callers must tolerate `NULL` IPv6 sockets. Incorrect call ordering can leave networking code without registered pernet storage. The setter API accepts raw socket pointers, so callers must manage socket references consistently.

## Test/Build Signals
Compile both IPv6-enabled and IPv6-disabled builds. Runtime signals include successful device creation in net namespaces and clean teardown without stale pernet socket pointers.
