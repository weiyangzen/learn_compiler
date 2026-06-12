# Research: sources/linux/net/9p/Kconfig

## Purpose
This Kconfig file exposes the 9P network protocol stack and its transport choices.

## Important APIs/data structures
- `NET_9P` is the main tristate for Plan 9 resource sharing support and selects `NETFS_SUPPORT`.
- Transport symbols include FD, virtio, Xen, USB gadget, and RDMA.
- `NET_9P_DEBUG` enables debug logging support.

## Control flow
Kconfig selection determines which 9pnet objects and transport modules compile. The main menu gates all transport choices under `if NET_9P`.

## Dependencies
Transport options depend on their underlying subsystems: virtio, Xen frontend, USB gadget/configfs/composite support, or INET/Infiniband/RDMA address translation. FD transport implies INET and UNIX.

## Integration points
The Makefile consumes these symbols to build `9pnet.o` and transport modules. `mod.c` can request transport modules by name at runtime when modules are enabled.

## Risks
Transport dependencies must match the actual transport source files or builds can fail. The debug flag changes exported debug state and logging behavior.

## Test/build signals
Configuration builds should cover built-in and modular `NET_9P`, each transport enabled/disabled, and debug on/off. Runtime mount tests should verify that requested transports are available or autoloaded.
