# Research: sources/linux/tools/testing/selftests/namespaces/siocgskns_test.c

## Purpose
This file tests `SIOCGSKNS`, the socket ioctl that returns a file descriptor for the network namespace associated with a socket. It verifies basic ioctl behavior, socket-held namespace lifetime, behavior across `setns()`, listns/file-handle integration, and multi-level namespace resurrection scenarios.

## Important APIs/Data Structures
Key APIs include `ioctl(sock, SIOCGSKNS)`, `socket()`, `socketpair()`, `sendmsg()`/`recvmsg()` with `SCM_RIGHTS`, `unshare(CLONE_NEWNET)`, `setns()`, `fstat()`, `open_by_handle_at(FD_NSFS_ROOT, ...)`, `name_to_handle_at()`, and `sys_listns()`. Constants include `SIOCGSKNS`, `FD_NSFS_ROOT`, and `FILEID_NSFS`. Namespace identity is checked through inode comparisons, namespace IDs, and nsfs handles.

## Control Flow
The early tests create sockets and compare the namespace fd returned by `SIOCGSKNS` against `/proc/self/ns/net`. Lifecycle tests create a network namespace in a child, pass a socket fd to the parent using `SCM_RIGHTS`, let the child exit, and assert the socket still exposes a live namespace fd. Other tests cover TCP, UDP, raw, and IPv6 sockets, non-socket failures, sockets created before `setns()`, multiple sockets in one namespace, and visibility of socket-kept namespaces in `listns()`. Later tests combine `SIOCGSKNS` with nsfs file handles and nested user/net namespace arrangements to verify owner-chain active-reference behavior.

## Dependencies
The suite depends on networking sockets, namespace creation permissions, nsfs file handles, `listns()`, procfs namespace entries, and shared filesystem utilities. Raw socket coverage may require elevated privileges and is optional in the test flow.

## Integration Points
This is the socket-specific active-reference integration suite. It connects network namespace lifetime with sockets, `listns()` visibility, file-handle reopening, and parent user namespace propagation.

## Risks
`SIOCGSKNS` may be unsupported and produce skips. Passing socket fds over Unix sockets requires careful control-message setup and cleanup. Tests that unshare the current network namespace must restore or isolate state correctly. Later resurrection scenarios are sensitive to kernel active-reference implementation details and user namespace permission policy.

## Test/Build Signals
Passing signals include matching inodes between returned namespace fds and expected netns descriptors, valid namespace fds after creator exit while a socket remains open, expected failure on non-socket fds, `listns()` visibility for socket-kept namespaces, and successful nsfs handle operations where supported.
