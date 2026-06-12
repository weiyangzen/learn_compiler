# Research: sources/linux/net/socket.c

## Purpose

`socket.c` is the top-level Linux BSD socket interface. It implements socket file operations, sockfs, socket allocation and release, protocol-family registration, socket syscalls, kernel socket helper APIs, timestamp/control-message helpers, ioctl routing, and compatibility handling.

## Important APIs and Data Structures

- `socket_file_ops` maps VFS operations to socket behavior: read, write, poll, ioctl, mmap, release, fasync, splice, io_uring, and fdinfo.
- `net_families[NPROTO]` plus `sock_register()`, `sock_unregister()`, and `sock_is_registered()` hold registered protocol families under RCU.
- `struct sockfs_inode`, `sock_fs_type`, and `sock_inode_cachep` implement the pseudo filesystem backing socket inodes.
- Allocation/lookup APIs include `sock_alloc()`, `sock_alloc_file()`, `sock_from_file()`, `sockfd_lookup()`, `sock_release()`, and `sock_create_lite()`.
- Syscall helpers implement `socket`, `socketpair`, `bind`, `listen`, `accept`, `connect`, `getsockname`, `getpeername`, `sendto`, `recvfrom`, `setsockopt`, `getsockopt`, `shutdown`, `sendmsg`, `sendmmsg`, `recvmsg`, and `recvmmsg`.
- Kernel callers use `sock_create()`, `sock_create_kern()`, `kernel_sendmsg()`, `kernel_recvmsg()`, `kernel_bind()`, `kernel_listen()`, `kernel_accept()`, `kernel_connect()`, `kernel_getsockname()`, `kernel_getpeername()`, and `kernel_sock_shutdown()`.

## Control Flow

Boot calls `sock_init()` as a core initcall. It initializes network sysctls, skbuffs, the socket inode cache, sockfs, netfilter, and PTP classification. Protocol implementations later call `sock_register()` to publish address families used by `__sock_create()`.

Socket creation validates family/type, optionally autoloads a protocol module, allocates a sockfs inode-backed `struct socket`, calls the family `create()` operation, takes module references for the resulting protocol ops, runs LSM hooks, and either returns a socket object or maps it to an fd with `sock_map_fd()`.

Read/write file operations build `msghdr` and iterator state, apply nonblocking and signal flags, then call protocol `recvmsg` or `sendmsg` through security hooks. The syscall paths copy addresses and message headers between user and kernel space, import/export iovecs, copy control messages, normalize flags, and call the protocol operations.

Option handling first runs LSM and optional cgroup BPF hooks, then dispatches `SOL_SOCKET` to core socket option code or protocol-specific callbacks. Ioctls route ownership, timestamp, namespace, bridge, VLAN, wireless, and netdevice commands to the right subsystem before falling back to protocol ioctl handlers.

## Dependencies

The file depends on VFS, pseudo filesystems, fd tables, usercopy, audit, LSM hooks, cgroup BPF, io_uring net hooks, network namespaces, skbuffs, protocol `proto_ops`, module loading/reference counting, RCU, netdevice ioctls, netfilter, timestamp/PTP helpers, compat syscall support, and architecture socketcall compatibility when enabled.

## Integration Points

Every socket protocol family integrates through `sock_register()` and `struct proto_ops`. Userspace reaches protocol implementations through the syscall helpers here. Kernel subsystems use exported helper APIs for in-kernel sockets. Tracing observes send/receive lengths, LSM and BPF hooks can enforce policy or rewrite options, and sockfs exposes socket inodes, xattrs, fdinfo, and proc socket counts.

## Risks

This file is a high-blast-radius compatibility boundary. User/kernel address copying must preserve POSIX truncation and error semantics. Module references must prevent protocol ops from unloading while sockets exist. RCU publication of `net_families` must synchronize unregister with creation. Partial send/receive, `sendmmsg`/`recvmmsg`, compat control messages, old/new timestamp ABIs, and socketcall multiplexing all have user-visible edge cases. Fd installation races are documented and must remain internally coherent.

## Test and Build Signals

Build coverage should include IPv4, IPv6, modules, `CONFIG_COMPAT`, `__ARCH_WANT_SYS_SOCKETCALL`, `CONFIG_PROC_FS`, `CONFIG_NETFILTER`, `CONFIG_WIRELESS`, and busy-poll variants. Runtime signals include passing socket syscall tests, LTP/net selftests, io_uring socket tests, compat 32-bit socket tests, timestamping tests, fd leak checks, module load/unload of protocol families, netns socket operations, and correct behavior for partial `sendmmsg`/`recvmmsg` returns.
