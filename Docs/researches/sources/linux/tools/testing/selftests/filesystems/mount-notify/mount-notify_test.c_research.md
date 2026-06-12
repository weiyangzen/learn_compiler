# Research: sources/linux/tools/testing/selftests/filesystems/mount-notify/mount-notify_test.c

## Purpose
This file tests fanotify mount namespace notifications for attach and detach events in a private chrooted mount namespace.

## Important APIs/Data Structures
The `fanotify` fixture stores three fanotify fds, an event buffer cursor, a temporary root mountpoint, original root fd, mount namespace fd, and root mount id. Helpers parse `struct fanotify_event_metadata` and `struct fanotify_event_info_mnt`, compare mount id sets, and verify current `listmount()` contents.

## Control Flow
Setup unshares a mount namespace, makes it private, mounts tmpfs, chroots into it, creates `/a` and `/b`, obtains the root mount id, and creates fanotify groups. Only the group retaining an add mark should receive events; remove and flush groups should return `EAGAIN`. Tests exercise bind, move, propagation, fsopen/fsmount/move_mount, reparenting, rmdir-induced detach, and pivot_root.

## Dependencies
It depends on fanotify mount events, `FAN_REPORT_MNT`, `FAN_MARK_MNTNS`, `listmount`, unique mount ids, mount namespaces, tmpfs, and the new mount API.

## Integration Points
The test connects fanotify event payloads with mount API operations and validates event mount ids against `statmount/listmount` observations.

## Risks
Ordering-sensitive notification assertions can fail if kernel event batching changes. Mount namespace and pivot-root operations require privileges and supported kernel features.

## Test/Build Signals
Passing output shows seven fixture tests with no leftover buffered notification data at teardown.
