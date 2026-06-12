# Research: sources/linux/net/sunrpc/sysfs.h

## Purpose
`sysfs.h` declares the SunRPC sysfs object wrappers and lifecycle hooks used by the client transport core and multipath layer. It is the local interface between generic SunRPC transport objects and the sysfs implementation in `sysfs.c`.

## Important APIs/data structures
- `struct rpc_sysfs_xprt_switch` embeds a `kobject` and stores the owning `struct net`, `struct rpc_xprt_switch`, and a representative `struct rpc_xprt`.
- `struct rpc_sysfs_xprt` embeds a `kobject` and stores its `struct rpc_xprt` plus parent `struct rpc_xprt_switch`.
- `rpc_sysfs_init()` and `rpc_sysfs_exit()` manage the top-level `sunrpc` sysfs kset and parent kobjects.
- `rpc_sysfs_client_setup()` and `rpc_sysfs_client_destroy()` attach and detach `rpc_clnt` objects.
- `rpc_sysfs_xprt_switch_setup()` and `rpc_sysfs_xprt_switch_destroy()` attach and detach transport switch kobjects.
- `rpc_sysfs_xprt_setup()` and `rpc_sysfs_xprt_destroy()` attach and detach individual transport kobjects.

## Control flow
- The SunRPC module initializes sysfs once through `rpc_sysfs_init()`.
- Transport-switch allocation calls the switch setup hook, then individual transport setup creates child transport objects.
- RPC client creation calls client setup after a switch object exists, allowing a sysfs symlink from the client to the switch.
- Destroy paths are symmetric: client, transport, and switch objects emit removal and drop kobject references in `sysfs.c`; final module cleanup calls `rpc_sysfs_exit()`.

## Dependencies
- The header relies on forward declarations from included users for `struct net`, `struct rpc_xprt`, `struct rpc_xprt_switch`, and `struct rpc_clnt`.
- It exposes Linux `struct kobject` fields, so users must include suitable kobject definitions before or alongside this header.
- The implementation depends on kobject lifetime rules, network namespace support, and SunRPC transport reference management.

## Integration points
- `xprt.c` uses the xprt destroy hook to remove transport sysfs entries.
- `xprtmultipath.c` uses switch and xprt setup hooks when allocating or adding transports.
- RPC client setup code uses the client hooks to expose client metadata and the transport-switch link.

## Risks
- The structs expose raw pointers to core transport and client objects; correctness depends on external reference/lifetime discipline rather than ownership in the sysfs wrapper itself.
- Because the header contains only declarations, configuration stubs or compile guards must be provided elsewhere if sysfs support is optional in a given build.
- Any change to object naming or parentage in `sysfs.c` has to preserve the assumptions implied by these setup/destroy hook pairs.

## Test/build signals
- Build signals are successful compilation of `xprt.c`, `xprtmultipath.c`, RPC client code, and `sysfs.c` against this header.
- Runtime signals are matching setup/destroy calls with no leaked kobjects during transport add/remove, client destroy, and module unload.
