# Research: sources/linux/kernel/power/user.c

## Purpose
`user.c` implements the `/dev/snapshot` misc device, allowing privileged userspace to drive hibernation image creation, image transfer, swap-page allocation, atomic restore, suspend-to-RAM handoff, and platform poweroff.

## Important APIs/Data Structures
- `struct snapshot_data` stores the active `snapshot_handle`, swap type, open mode, frozen/ready/platform flags, bitmap ownership, and resume device.
- `snapshot_open()` acquires the hibernation singleton, initializes read or write mode, and sends PM prepare notifiers.
- `snapshot_read()` streams image pages from `snapshot_read_next()` to userspace.
- `snapshot_write()` streams userspace-provided pages into `snapshot_write_next()`.
- `snapshot_ioctl()` implements `SNAPSHOT_FREEZE`, `SNAPSHOT_UNFREEZE`, `SNAPSHOT_CREATE_IMAGE`, `SNAPSHOT_ATOMIC_RESTORE`, `SNAPSHOT_FREE`, `SNAPSHOT_PREF_IMAGE_SIZE`, `SNAPSHOT_GET_IMAGE_SIZE`, `SNAPSHOT_AVAIL_SWAP_SIZE`, `SNAPSHOT_ALLOC_SWAP_PAGE`, `SNAPSHOT_FREE_SWAP_PAGES`, `SNAPSHOT_S2RAM`, `SNAPSHOT_PLATFORM_SUPPORT`, `SNAPSHOT_POWER_OFF`, and `SNAPSHOT_SET_SWAP_AREA`.
- `snapshot_set_swap_area()` maps a userspace resume device and offset to a kernel swap type, with compat layout handling.

## Control Flow
Opening `/dev/snapshot` requires hibernation availability and exclusive hibernation access. Read-only opens represent image creation and initialize the swap type from the configured resume device. Write-only opens represent image restore, request device-probe waiting, create basic memory bitmaps, and prepare for image input. Read-write opens are rejected.

Userspace normally freezes tasks with `SNAPSHOT_FREEZE`, creates an image with `SNAPSHOT_CREATE_IMAGE`, reads it page-by-page, allocates/free swap blocks as needed, optionally enters `SNAPSHOT_S2RAM` or `SNAPSHOT_POWER_OFF`, and finally closes the device. For restore, userspace writes an image into the snapshot stream, calls `SNAPSHOT_ATOMIC_RESTORE`, and the kernel attempts `hibernation_restore()`.

`snapshot_release()` frees image memory, clears resume-device tracking, releases swap pages, thaws tasks if still frozen, frees bitmaps it owns, sends post hibernation/restore notifiers, and releases the hibernation singleton.

## Dependencies
- Hibernation orchestration from `hibernate.c`.
- Snapshot memory streaming from `snapshot.c`.
- Swap allocation helpers from `swap.c`.
- Process freezer, filesystem sync, PM notifiers, console/GFP cleanup, CPU/device hotplug locking, misc devices, capability checks, and uaccess helpers.
- ABI definitions from `linux/suspend_ioctls.h`.

## Integration Points
- Registers misc device `snapshot` with minor `SNAPSHOT_MINOR` at `device_initcall`.
- `is_hibernate_resume_dev()` lets other code identify the active resume device selected through the snapshot interface.
- Userspace hibernation tools can bypass the kernel's built-in swap writer while reusing kernel snapshot and atomic restore primitives.
- `SNAPSHOT_S2RAM` bridges from userspace hibernation preparation into `suspend_devices_and_enter(PM_SUSPEND_MEM)`.

## Risks
- The ABI is highly stateful: many ioctls require the correct open mode, frozen state, readiness, and image stream position.
- Missing `SNAPSHOT_UNFREEZE` or abnormal close must thaw tasks and restore GFP masks reliably.
- `SNAPSHOT_SET_SWAP_AREA` is forbidden while kernel-tracked swsusp swap allocations exist to avoid conflicts.
- `need_wait` is global state for delayed device probing and assumes serialized access through the hibernation singleton.
- Atomic restore can transfer control away from the current kernel; failure-only code after it must be robust.

## Test/Build Signals
- Build requires hibernation and misc-device support, with compat ioctl coverage under `CONFIG_COMPAT`.
- Runtime smoke tests open `/dev/snapshot` read-only and write-only, verify permission failures without `CAP_SYS_ADMIN`, and validate ioctl state errors.
- End-to-end userspace hibernation tests should exercise image create/read, image write/finalize/restore, swap area setup, and release cleanup.
- Failure tests should verify task thawing, bitmap freeing, and swap-page cleanup after interrupted sessions.
