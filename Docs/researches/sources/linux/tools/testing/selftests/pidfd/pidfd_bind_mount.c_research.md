# Research: sources/linux/tools/testing/selftests/pidfd/pidfd_bind_mount.c

## Purpose
Tests that pidfds can participate in mount APIs: cloning a detached pidfd mount, attaching it into the filesystem, and reopening pidfds through procfs or the bind mount.

## Important APIs/Data Structures
Uses fixture `pidfd_bind_mount` with a temporary path, temporary fd, pidfd, stat snapshots, pidfs generation numbers, and `must_unmount`. Calls `sys_pidfd_open()`, `sys_open_tree()`, `move_mount()`, `FS_IOC_GETVERSION`, `fstat()`, and `openat()`.

## Control Flow
Fixture setup unshares the mount namespace, creates a temporary file path, opens a pidfd for self, and records stat and generation identity. Tests clone the pidfd mount with `open_tree(AT_EMPTY_PATH)`, attach it over the temp path with `move_mount()`, reopen via `/proc/self/fd/<pidfd>`, and verify reopened objects have the same device, inode, and generation.

## Dependencies
Depends on mount namespaces, pidfs, `open_tree`, `move_mount`, filesystem wrapper declarations, procfs fd paths, and kselftest harness support.

## Integration Points
Exercises pidfs integration with modern VFS mount APIs.

## Risks
Requires mount API support and permission to unshare mount namespaces. The fixture mounts over a temporary file path and must unmount during teardown when `must_unmount` is set.

## Test/Build Signals
Passes confirm successful detached mount creation, mount attachment, procfs reopen, bind-mount reopen, and identity preservation via `fstat()` plus `FS_IOC_GETVERSION`.
