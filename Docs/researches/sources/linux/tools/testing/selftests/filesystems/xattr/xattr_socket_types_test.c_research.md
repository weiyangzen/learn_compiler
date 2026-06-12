# Research: sources/linux/tools/testing/selftests/filesystems/xattr/xattr_socket_types_test.c

## Purpose
Tests `user.*` xattrs on socket file descriptors from several socket families, including abstract Unix sockets that have no pathname.

## Important APIs/Data Structures
Uses fixture variants for `AF_INET`, `AF_INET6`, `AF_NETLINK`, and `AF_PACKET`, plus a separate abstract `AF_UNIX` fixture. Exercises `fsetxattr`, `fgetxattr`, `flistxattr`, and `fremovexattr`.

## Control Flow
Fixture setup opens the requested socket and skips unsupported or permission-denied families. Tests set, retrieve, list, remove, and recheck xattrs on socket fds.

## Dependencies
Requires socket families to be enabled and accessible, Linux netlink headers, xattr fd operations, and kselftest harness macros.

## Integration Points
Validates sockfs xattr behavior across networking subsystems, extending the focused AF_UNIX sockfs tests.

## Risks
`AF_PACKET` and netlink may require capabilities or kernel config. Unsupported families are intentionally skipped rather than failed.

## Test/Build Signals
Harness output reports skipped variants for unavailable sockets and failures for xattr syscall regressions.
