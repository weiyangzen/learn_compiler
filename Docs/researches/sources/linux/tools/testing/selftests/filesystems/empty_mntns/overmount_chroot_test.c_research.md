# Research: sources/linux/tools/testing/selftests/filesystems/empty_mntns/overmount_chroot_test.c

## Purpose
Regression test for chrooting into the top layer of repeatedly overmounted tmpfs mount points.

## Important APIs/Data Structures
`enter_userns`, `unshare(CLONE_NEWNS)`, `mount`, `pivot_root`, `umount2`, `chroot`, `get_unique_mnt_id`, `statmount_alloc`, and kselftest harness.

## Control Flow
A child enters a user and mount namespace, makes mounts private, creates a tmpfs root with `pivot_root`, mounts tmpfs at `/newroot`, records its mount id and marker, overmounts `/newroot` five times with tmpfs while recording ids and layer markers, verifies the visible `/newroot` id is the top layer, chroots into it, confirms `/` has that same mount id, checks only the top layer marker is visible, and validates the root filesystem type is tmpfs.

## Dependencies
Requires user namespaces, mount namespace and tmpfs support, `pivot_root`, statmount wrappers, and CAP_SYS_ADMIN in the new user namespace.

## Integration Points
Shares empty mount namespace helpers for mount counting and statmount access but focuses on overmount/chroot VFS behavior.

## Risks
Multiple mount operations can fail under container restrictions. Failure diagnostics are numeric child exits. The test assumes hidden lower-layer markers remain inaccessible after chroot.

## Test/Build Signals
Single kselftest harness test `overmount_chroot`; parent asserts child exit zero.
