# Research: sources/linux/net/sunrpc/sunrpc.h

## Purpose
`sunrpc.h` is an internal SunRPC header shared by implementation files in this subsystem. It defines a small RPC buffer wrapper, a loopback-socket helper, and internal cross-file function declarations.

## Important APIs/Data Structures
- `struct rpc_buffer` prefixes dynamically allocated RPC buffers with their allocated length and a flexible data area.
- `sock_is_loopback(struct sock *sk)` checks the cached destination device for `NETIF_F_LOOPBACK` under RCU.
- Internal declarations include RPC client notifier registration, auth domain cleanup, service socket buffer update, and server authentication entry point.

## Control Flow
The only executable logic is `sock_is_loopback`. It enters an RCU read-side critical section, dereferences `sk->sk_dst_cache`, checks for an attached device with loopback features, exits RCU, and returns a boolean integer.

## Dependencies
The header includes `<linux/net.h>` for socket and network device related types. Its declarations are implemented by other SunRPC files in this subsystem, including `sched.c`, `svc.c`, `svcauth.c`, and module initialization code.

## Integration Points
- `sched.c` uses `struct rpc_buffer` for `rpc_malloc` and `rpc_free`.
- `svcauth.c` exposes `svc_authenticate` here for service dispatch code.
- `sunrpc_syms.c` calls `auth_domain_cleanup`.
- Client notifier and service socket buffer declarations connect to code outside this listed subset.

## Risks
- `sock_is_loopback` relies on a cached route; if the cache is absent or stale, the result is conservative rather than authoritative.
- Since this is an internal header, changing prototypes can break multiple SunRPC implementation files at once.
- The flexible array buffer layout is part of allocator/free logic; changing it would affect `container_of` use in `sched.c`.

## Test/Build Signals
- Build success across SunRPC implementation files is the main signal.
- Runtime signals for `struct rpc_buffer` are correct request/reply buffer allocation and freeing in scheduler code.
- Runtime signals for `sock_is_loopback` depend on callers outside this subset, but route-cache RCU correctness is compile- and lockdep-sensitive.
