# Research: sources/linux/tools/testing/selftests/filesystems/mount-notify/mount-notify_test_ns.c

## Purpose
This file extends mount notification testing to user namespaces, ensuring permitted marks work inside the created namespace and forbidden marks against the original namespace/root are rejected.

## Important APIs/Data Structures
The fixture is similar to `mount-notify_test.c` but also stores `orig_ns_fd`. `mark_types` covers filesystem, mount, and inode marks used to prove allowed local watching, while `mark_cmds` controls add/remove/flush behavior for mount namespace marks.

## Control Flow
Setup saves the original mount namespace, enters a user namespace via `setup_userns()`, mounts/chroots a tmpfs test root, validates ordinary fanotify marks on the namespace-owned tmpfs, rejects marks on the original root/namespace, and installs mount namespace notification marks. The test cases then mirror bind, move, propagation, fsmount, reparent, rmdir, and pivot_root scenarios.

## Dependencies
It depends on user namespace support, fanotify permission checks, `FAN_REPORT_FID`, `FAN_REPORT_MNT`, `FAN_MARK_MNTNS`, tmpfs, and mount APIs.

## Integration Points
It validates that fanotify mount namespace watching composes correctly with user namespace isolation and the local `utils.h` namespace helpers.

## Risks
Permission behavior is kernel-version-sensitive. Setup can skip/fail if unprivileged user namespaces, fanotify, or fuse-like namespace operations are restricted.

## Test/Build Signals
Passing output mirrors the non-namespace mount-notify cases while also proving original namespace marks are denied.
