# Research: sources/linux/net/sunrpc/Makefile

## Purpose

`net/sunrpc/Makefile` defines how the SunRPC core, GSS authentication, and RPC-over-RDMA transport objects are built.

## Important APIs and Data Structures

- `obj-$(CONFIG_SUNRPC) += sunrpc.o` builds the core SunRPC aggregate object.
- `obj-$(CONFIG_SUNRPC_GSS) += auth_gss/` includes GSS authentication support.
- `obj-$(CONFIG_SUNRPC_XPRT_RDMA) += xprtrdma/` includes RPC-over-RDMA transport.
- `sunrpc-y` lists core objects, including clients, transports, schedulers, auth, service side, address conversion, rpcbind, XDR, cache, pipefs, sysfs, and multipath.
- Conditional additions include `debugfs.o`, `backchannel_rqst.o`, `stats.o`, and `sysctl.o`.

## Control Flow

There is no runtime control flow. Kbuild aggregates listed objects into `sunrpc.o` and includes optional directories or objects based on configuration symbols.

## Dependencies

The Makefile depends on symbols declared in SunRPC Kconfig and broader kernel config symbols such as `PROC_FS` and `SYSCTL`.

## Integration Points

SunRPC users link against the `sunrpc` module or built-in object assembled here. The presence of `addr.o` in `sunrpc-y` makes the address conversion helpers available to RPC core and exported users.

## Risks

The object list is the authoritative build composition for SunRPC core. Missing a required object can lead to unresolved symbols or disabled functionality; adding an object under the wrong conditional can bloat minimal builds or break configurations without its dependencies.

## Test and Build Signals

Build validation should cover `CONFIG_SUNRPC=y/m`, `CONFIG_SUNRPC_GSS`, `CONFIG_SUNRPC_XPRT_RDMA`, `CONFIG_SUNRPC_DEBUG`, `CONFIG_SUNRPC_BACKCHANNEL`, `CONFIG_PROC_FS`, and `CONFIG_SYSCTL`. Link success of `sunrpc.o`, `auth_gss/`, and `xprtrdma/` is the primary signal.
