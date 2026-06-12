# Research: sources/linux/tools/testing/selftests/filesystems/statmount/statmount_test.c

## Purpose
This standalone kselftest validates `statmount()` and `listmount()` fields, string sizing, ordering, fd-based lookup, and behavior on unmounted-but-open mounts.

## Important APIs/Data Structures
Global state tracks a temporary chroot root, original root fd, root/parent unique mount ids, old mount ids, and an open `/proc/self/mountinfo` stream. `known_fs` lists recognized filesystem names. Helpers include `write_file()`, `get_mnt_id()`, `setup_namespace()`, `setup_mount_tree()`, and `test_statmount_string()`.

## Control Flow
`main()` checks syscall support, creates a user/mount/pid namespace, maps ids, mounts a bind root, chroots into it, then runs a 17-test plan. Tests check empty-root listmount, zero masks, mount and superblock basics, mount root/point/type/options, string overflow behavior, mount tree pagination, fd-based statmount inside/outside chroot, and fd-based statmount after detach.

## Dependencies
It depends on statx unique mount ids, mountinfo format, user/mount/pid namespaces, chroot, tmpfs/bind mounts, `statmount.h`, and `kselftest.h`.

## Integration Points
This is the primary syscall behavior test for fields consumed by other listed tests, including mount notification and namespace tests.

## Risks
String and mount option comparisons are sensitive to mountinfo formatting and generic option filtering. Namespace setup requires writing uid/gid maps and may be restricted.

## Test/Build Signals
Passing execution reports all 17 planned kselftest results and exits pass if no fail/error counters remain.
