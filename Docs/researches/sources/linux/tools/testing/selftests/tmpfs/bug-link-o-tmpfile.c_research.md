# Research: sources/linux/tools/testing/selftests/tmpfs/bug-link-o-tmpfile.c

## Purpose
This root-only tmpfs regression test verifies that linking an `O_TMPFILE` inode into a tmpfs with a tight inode limit does not corrupt tmpfs inode accounting.

## Important APIs and Data Structures
It uses kselftest TAP helpers, `unshare(CLONE_NEWNS)`, `mount(..., MS_PRIVATE|MS_REC)`, a tmpfs mount with `nr_inodes=3`, `openat(..., O_TMPFILE)`, and `linkat(..., AT_EMPTY_PATH)`.

## Control Flow
`main()` checks root, unshares the mount namespace, makes mounts private, mounts a small tmpfs on `/tmp`, opens an anonymous temporary file, links it as `/tmp/1`, closes it, then opens a second anonymous temporary file. The second open is the accounting proof.

## Dependencies
It depends on root privileges, mount namespace support, tmpfs, `O_TMPFILE`, `AT_EMPTY_PATH`, and kselftest.

## Integration Points
It is built by the tmpfs Makefile and tests tmpfs VFS accounting through normal syscall interfaces.

## Risks
The test mounts over `/tmp` inside its mount namespace, so namespace isolation is critical. Environments without user namespace/mount permissions skip or fail depending on errno. Failure before cleanup can leave mounts only within the test namespace.

## Test/Build Signals
Success reports one passed kselftest. Non-root and unsupported `unshare` skip; mount/open/link failures produce fail messages with errno.
