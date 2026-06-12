# Research: sources/linux/tools/testing/selftests/filesystems/xattr/xattr_socket_test.c

## Purpose
Verifies path-based extended attribute operations on Unix domain socket filesystem inodes across stream, datagram, and seqpacket socket types.

## Important APIs/Data Structures
Uses kselftest fixtures/variants, `sockaddr_un`, path xattr syscalls (`setxattr`, `getxattr`, `listxattr`, `removexattr`, `lsetxattr`, `lgetxattr`), and constants for `user.testattr` values.

## Control Flow
Fixture setup creates a socket path under `/tmp`, binds a Unix socket, then each test mutates or reads xattrs through the path. Trusted-xattr tests use a separate fixture and skip when `CAP_SYS_ADMIN` is missing.

## Dependencies
Depends on Unix sockets, filesystem support for socket inodes, xattr support, and `kselftest_harness.h`.

## Integration Points
Complements fd-based sockfs xattr tests by validating path-based socket files on the backing filesystem.

## Risks
Assumes `/tmp` supports the tested xattr namespace and Unix socket binding. Trusted namespace behavior varies with privilege and LSM policy.

## Test/Build Signals
`TEST_HARNESS_MAIN` emits per-case kselftest results; failures show unexpected errno, missing xattr names, or value mismatches.
