# Research: sources/linux/net/tipc/Makefile

## Purpose
This Makefile defines how the Linux TIPC layer is built. It collects the core protocol implementation into `tipc.o` and conditionally adds media, sysctl, crypto, and diagnostic objects based on configuration.

## Important APIs/Data Structures
The main build target is `obj-$(CONFIG_TIPC) := tipc.o`. The `tipc-y` object list includes `addr.o`, `bcast.o`, `bearer.o`, `core.o`, `link.o`, `discover.o`, `msg.o`, `name_distr.o`, `subscr.o`, `monitor.o`, `name_table.o`, `net.o`, `netlink.o`, `netlink_compat.o`, `node.o`, `socket.o`, `eth_media.o`, `topsrv.o`, `group.o`, and `trace.o`. Optional entries add `udp_media.o`, `ib_media.o`, `sysctl.o`, and `crypto.o`. `obj-$(CONFIG_TIPC_DIAG)` builds `tipc_diag.o` from `diag.o`.

## Control Flow
There is no runtime control flow. kbuild assembles the object list according to config symbols. `CFLAGS_trace.o += -I$(src)` adds an include path specifically for trace object compilation.

## Dependencies
The build rules depend on `CONFIG_TIPC`, `CONFIG_TIPC_MEDIA_UDP`, `CONFIG_TIPC_MEDIA_IB`, `CONFIG_SYSCTL`, `CONFIG_TIPC_CRYPTO`, and `CONFIG_TIPC_DIAG`.

## Integration Points
This file connects TIPC Kconfig decisions to the implementation files. In this work item, it directly includes `addr.o`, `bcast.o`, `bearer.o`, and `core.o`, which correspond to the listed TIPC sources, and it enables headers such as `addr.h`, `bcast.h`, `bearer.h`, and `core.h` to serve as internal contracts.

## Risks
Object ordering matters for module init and symbol resolution inside `tipc.o`. Optional objects must match preprocessor guards in headers and C files. Adding a source file to headers without adding the object here would cause unresolved symbols when the feature is enabled.

## Test/Build Signals
Expected signals include successful `tipc.o` build for `CONFIG_TIPC=y` and `m`, optional object inclusion for UDP/IB/sysctl/crypto, successful `tipc_diag.o` build when diagnostics are enabled, and no unresolved internal TIPC symbols across configuration combinations.
