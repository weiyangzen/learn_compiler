# Research: sources/linux/tools/testing/selftests/filesystems/xattr/xattr_sockfs_test.c

## Purpose
Validates fd-based `user.*` xattr support and limit enforcement on anonymous sockfs socket inodes.

## Important APIs/Data Structures
Defines sockfs limit constants `SIMPLE_XATTR_MAX_NR` and `SIMPLE_XATTR_MAX_SIZE`, uses `XATTR_SIZE_MAX`, and exercises `fsetxattr`, `fgetxattr`, `flistxattr`, and `fremovexattr`.

## Control Flow
Each fixture creates an `AF_UNIX` stream socket. Tests cover basic set/get/list/remove, update and flag semantics, empty values, size queries, small buffers, count limits, total value limits, re-add after removal, and per-inode isolation.

## Dependencies
Requires sockfs xattr support, Unix sockets, xattr UAPI, and kselftest harness.

## Integration Points
Targets kernel sockfs simple-xattr implementation and checks that `system.sockprotoname` remains visible while user attributes are mutable.

## Risks
Limit constants must match kernel behavior. Large xattr tests allocate and write 64 KiB values and may expose filesystem or VFS limit differences.

## Test/Build Signals
Harness failures identify errno mismatches such as missing `ENOSPC`, `ENODATA`, or `ERANGE`, and value/list mismatches.
