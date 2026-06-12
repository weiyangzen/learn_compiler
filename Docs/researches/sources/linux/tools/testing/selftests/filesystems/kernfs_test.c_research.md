# Research: sources/linux/tools/testing/selftests/filesystems/kernfs_test.c

## Purpose
This selftest verifies that kernfs files that cannot have extended attributes report empty xattr lists and `ENODATA` for unknown xattrs.

## Important APIs/Data Structures
The tests use `flistxattr()` and `fgetxattr()` on `/sys/kernel/warn_count`. There are no custom data structures.

## Control Flow
`kernfs_listxattr` opens the sysfs file read-only and expects a zero-length xattr list. `kernfs_getxattr` opens the same file and expects `fgetxattr("user.foo")` to fail with `ENODATA`.

## Dependencies
It depends on sysfs exposing `/sys/kernel/warn_count`, kernfs xattr behavior, and the kselftest harness. `wrappers.h` is included for local syscall/test helpers.

## Integration Points
The test checks a kernfs-backed sysfs file and therefore validates generic kernfs xattr handling visible to userspace.

## Risks
Systems without `/sys/kernel/warn_count` or with restricted sysfs access will fail setup. The test assumes that this file can never have user xattrs.

## Test/Build Signals
Passing kselftest output contains two tests: `kernfs_listxattr` and `kernfs_getxattr`.
