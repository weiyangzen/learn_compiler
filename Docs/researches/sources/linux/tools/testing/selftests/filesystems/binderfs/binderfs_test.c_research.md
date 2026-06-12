# Research: sources/linux/tools/testing/selftests/filesystems/binderfs/binderfs_test.c

## Purpose
Functional and stress tests for Android binderfs mounting, binder device creation/removal, feature files, user namespace operation, and UAF regressions.

## Important APIs/Data Structures
`unshare(CLONE_NEWNS/CLONE_NEWUSER)`, `mount(..., 'binder')`, `binder-control`, `ioctl(BINDER_CTL_ADD)`, `ioctl(BINDER_VERSION)`, binderfs feature files, uid/gid map writes, pthreads, and kselftest harness.

## Control Flow
`__do_binderfs_test` enters a private mount namespace, mounts binderfs, adds `my-binder`, opens it, checks `BINDER_VERSION`, unlinks it, verifies `binder-control` cannot be deleted, and opens expected feature files. Privileged and unprivileged tests run that helper directly or in a mapped user namespace. The stress test creates a user/mount namespace child, mounts binderfs, creates 1000 binder devices, detaches the mount, then issues `BINDER_VERSION` concurrently on retained fds to catch lifetime bugs.

## Dependencies
Requires binderfs kernel support, Android binder UAPI headers, mount/user namespace permissions, pthreads, and sufficient file descriptor limits for the stress test.

## Integration Points
Targets binderfs VFS and binder device lifetime code paths, including named regression commits for UAF prevention.

## Risks
Stress opens many fds and devices. User namespace setup depends on `/proc/<pid>/uid_map`, `/proc/<pid>/gid_map`, and `setgroups`. Missing binderfs is represented as skip in functional tests but an assertion in some stress child paths.

## Test/Build Signals
Kselftest harness reports privileged, unprivileged, and stress tests; missing binderfs can skip selected tests.
