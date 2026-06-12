# Research: sources/linux/net/sunrpc/sysfs.c

## Purpose
`sysfs.c` exposes SunRPC clients, transport switches, and individual transports under `/sys/kernel/sunrpc`. It provides read-only status attributes and controlled mutation attributes for adding transports, changing destination addresses, and marking non-main transports online, offline, removed, or deleted.

## Important APIs/data structures
- `struct xprt_addr` defers freeing replaced address strings via RCU.
- Top-level objects: `rpc_sunrpc_kset`, `rpc_sunrpc_client_kobj`, and `rpc_sunrpc_xprt_switch_kobj`.
- Kobject wrapper structs come from `sysfs.h`: `rpc_sysfs_xprt_switch` and `rpc_sysfs_xprt`; this file also uses `struct rpc_sysfs_client` from SunRPC client definitions.
- Attribute groups expose client fields (`rpc_version`, `program`, `max_connect`), transport fields (`dstaddr`, `srcaddr`, `xprtsec`, `xprt_info`, `xprt_state`, `del_xprt`), and switch fields (`xprt_switch_info`, `add_xprt`).
- Lifecycle functions include `rpc_sysfs_init()`, `rpc_sysfs_exit()`, `rpc_sysfs_client_setup/destroy()`, `rpc_sysfs_xprt_switch_setup/destroy()`, and `rpc_sysfs_xprt_setup/destroy()`.

## Control flow
- `rpc_sysfs_init()` creates the `sunrpc` kset and the `rpc-clients` and `xprt-switches` top-level kobjects.
- Client setup allocates a namespace-aware `clnt-%d` kobject, stores backpointers to the `rpc_clnt` and `rpc_xprt_switch`, emits `KOBJ_ADD`, and creates a `switch` symlink to the switch object.
- Switch setup allocates `switch-%d`, chooses the namespace from `xps_net` or the main transport, stores backpointers, and emits `KOBJ_ADD`.
- Transport setup allocates `xprt-%d-%s` beneath its switch object, stores transport and switch pointers, and emits `KOBJ_ADD`.
- Show handlers take guarded references with `refcount_inc_not_zero()`, `xprt_get()`, or `xprt_switch_get()`, format current state, then drop references.
- `add_xprt` store clones the main transport's create arguments, creates a new transport with `xprt_create_transport()`, adds it to the switch, and drops its local reference.
- `dstaddr` store validates TCP, TCP-TLS, or RDMA transports, locks the transport, replaces `RPC_DISPLAY_ADDR` under RCU, parses the new socket address while preserving the port, and forces disconnect.
- `xprt_state` and `del_xprt` stores lock non-main transports and call `xprt_set_offline_locked()`, `xprt_set_online_locked()`, or `xprt_delete_locked()` as appropriate.

## Dependencies
- Kernel kobject, kset, sysfs, and network namespace support.
- SunRPC client and transport internals: `rpc_clnt`, `rpc_xprt`, `rpc_xprt_switch`, transport state bits, address strings, and transport class identifiers.
- Multipath APIs from `xprtmultipath.c`, including switch reference management and add/remove helpers.
- Generic transport creation and connection control from `xprt.c`.
- Address helpers such as `rpc_pton()`, `rpc_get_port()`, and `rpc_set_port()`.

## Integration points
- `xprt_alloc()`/`xprt_free()` and `xprt_switch_alloc()`/free paths call the setup and destroy helpers to keep sysfs state aligned with transport lifetime.
- RPC client setup links clients to switches so userspace can traverse from a client to its transport group.
- Sysfs mutation attributes are a userspace control plane for transport multipathing and failover.
- Network namespace methods ensure sysfs objects are shown in the correct namespace context.

## Risks
- The source snapshot contains an apparent duplicate `rpc_sysfs_object_alloc("xprt-switches", ...)` line in `rpc_sysfs_init()`, which is a compile or logic hazard depending on exact syntax.
- Several show paths call `xprt_put(xprt)` even when `xprt` may be `NULL`; this depends on `xprt_put()` tolerating NULL.
- `dstaddr` replacement changes address strings and socket addresses separately; failures after string allocation need careful cleanup to avoid leaked strings or stale address state.
- State-changing sysfs stores must reject the main transport, otherwise a user could remove the only required path.
- Kobject backpointers are raw and rely on transport/client lifetime ordering plus guarded reference acquisition to avoid use-after-free.

## Test/build signals
- Build should cover sysfs enabled with TCP, TCP-TLS, and RDMA transport identifiers visible to this file.
- Runtime checks should verify `/sys/kernel/sunrpc/rpc-clients` and `/sys/kernel/sunrpc/xprt-switches` creation and removal across module lifecycle.
- Attribute tests should read client and transport status, add a transport to a switch, change `dstaddr`, and verify forced reconnect behavior.
- Negative tests should reject unsupported transport address changes, invalid state strings, main transport removal, and removal of online transports.
