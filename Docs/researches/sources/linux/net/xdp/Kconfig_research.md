# Research: sources/linux/net/xdp/Kconfig

## Purpose

`Kconfig` defines build options for AF_XDP sockets and their socket diagnostic interface.

## Important APIs/Data Structures

- `CONFIG_XDP_SOCKETS` is a boolean option for AF_XDP socket support and depends on `BPF_SYSCALL`.
- `CONFIG_XDP_SOCKETS_DIAG` is a tristate option for PF_XDP monitoring through SOCK_DIAG and depends on `XDP_SOCKETS`.

## Control Flow

When `XDP_SOCKETS` is enabled, Kbuild includes the AF_XDP socket, UMEM, queue, map, and buffer-pool implementation. When diagnostic support is enabled, it builds the `xsk_diag` module or built-in object.

## Dependencies

AF_XDP requires BPF syscall support because XSKMAP and XDP redirection are part of the feature. Diagnostic support requires the base AF_XDP socket family.

## Integration Points

`sources/linux/net/xdp/Makefile` consumes these symbols. The enabled code registers PF_XDP sockets, XSKMAP BPF map operations, netdevice hooks, and optional NETLINK_SOCK_DIAG dumping.

## Risks

Disabling `XDP_SOCKETS` removes all dependent AF_XDP functionality even if drivers support XDP. Diagnostic support can be a module, so tools such as `ss` may not see PF_XDP state unless it is built or loaded.

## Test/Build Signals

Build checks should cover `XDP_SOCKETS=y/n`, `XDP_SOCKETS_DIAG=y/m/n`, and the dependency on `BPF_SYSCALL`. Runtime checks include PF_XDP socket creation and optional SOCK_DIAG dumps.
