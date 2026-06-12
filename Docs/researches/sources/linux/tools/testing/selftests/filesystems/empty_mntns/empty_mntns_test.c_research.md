# Research: sources/linux/tools/testing/selftests/filesystems/empty_mntns/empty_mntns_test.c

## Purpose
Tests `unshare(UNSHARE_EMPTY_MNTNS)` semantics, nullfs root properties, mount counting, cwd reset, repeated unshare, and overmounting the empty root.

## Important APIs/Data Structures
`unshare(UNSHARE_EMPTY_MNTNS)`, `CLONE_NEWUSER`, `CLONE_NEWNS`, `listmount`, `statmount`, `get_unique_mnt_id`, `statmount_alloc`, `fsopen/fsmount`, `chroot`, `fchdir`, and kselftest fixtures.

## Control Flow
A support probe checks the flag in a user namespace. Tests fork children that enter a user namespace, create an empty mount namespace, and assert exactly one root mount with cwd on the same mount. Additional tests combine with user and UTS/IPC namespaces, check `EPERM` without caps, start from many source mounts, ensure cwd is reset to root, inspect statmount root attributes and parent id, confirm listmount returns only root, verify repeated unshare creates a new root mount id, and mount tmpfs over the immutable nullfs root to create a usable filesystem.

## Dependencies
Requires user namespace support, new empty mount namespace flag, listmount/statmount syscalls, tmpfs, new mount API wrappers, and kselftest harness.

## Integration Points
Primary unshare-path companion to the clone3 empty mount namespace tests.

## Risks
Unsupported kernels are skipped only through the fixture probe; later partial UAPI support can fail individual tests. Child `_exit` codes encode failure locations rather than printing detailed diagnostics.

## Test/Build Signals
Kselftest fixture reports pass/fail/skip per scenario.
