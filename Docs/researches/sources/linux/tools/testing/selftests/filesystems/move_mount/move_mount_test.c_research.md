# Research: sources/linux/tools/testing/selftests/filesystems/move_mount/move_mount_test.c

## Purpose
This file tests `MOVE_MOUNT_BENEATH`, including rootfs replacement, chroot edge cases, and locked mount transfer/containment semantics.

## Important APIs/Data Structures
Helpers include `get_unique_mnt_id_fd()`, `setup_locked_overmount()`, and `create_detached_tmpfs()`. The fixture stores the original root unique mount id. The file uses `open_tree`, `move_mount`, `statmount`, `setup_userns()`, tmpfs, and mount ids.

## Control Flow
Setup creates a private mount namespace and records `/`'s mount id. Tests clone mount trees, move them beneath `/` or `/mnt_dir`, chroot into the new root, detach displaced mounts, and assert parent/child mount id relationships. User namespace cases verify `MNT_LOCKED` transfers from displaced mounts to inserted mounts.

## Dependencies
It depends on new mount API wrappers, `STATX_MNT_ID_UNIQUE`, `STATMOUNT_MNT_BASIC`, tmpfs, mount/user namespaces, and libcap-backed utilities.

## Integration Points
It integrates `move_mount` behavior with `statmount` introspection and the local namespace helpers from `../utils.c`.

## Risks
The tests are privilege- and kernel-feature-sensitive. Chroot and mount stack manipulation can leave process-local state changed, so fixture namespace isolation is essential.

## Test/Build Signals
Passing tests demonstrate successful beneath moves, expected `EINVAL` failures, correct parent ids, and proper locked mount containment.
