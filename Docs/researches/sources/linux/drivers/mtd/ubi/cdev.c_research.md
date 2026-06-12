# Research: sources/linux/drivers/mtd/ubi/cdev.c

## Purpose
`cdev.c` implements all UBI character-device entry points exposed to user space. It handles whole-device ioctls on `/dev/ubiX`, per-volume reads/writes/ioctls on `/dev/ubiX_Y`, and control-device attach/detach ioctls on `/dev/ubi_ctrl`.

## Important APIs and Data Structures
- `ubi_vol_cdev_operations` provides open, release, llseek, read, write, fsync, and ioctl for volume devices.
- `ubi_cdev_operations` exposes device-level ioctls for volume creation, removal, resize, rename, PEB checks, scrubbing, and erase-counter reporting.
- `ubi_ctrl_cdev_operations` exposes UBI attach/detach operations for MTD devices.
- `struct ubi_volume_desc` is stored in `file->private_data` for volume files and tracks the opened mode.
- `get_exclusive()` and `revoke_exclusive()` transition an already-open volume descriptor into and out of exclusive mode for update and atomic LEB-change operations.
- User ABI structures include `ubi_mkvol_req`, `ubi_rsvol_req`, `ubi_rnvol_req`, `ubi_leb_change_req`, `ubi_map_req`, `ubi_attach_req`, `ubi_ecinfo_req`, and `ubi_set_vol_prop_req`.

## Control Flow
Volume open maps the inode major/minor to `ubi_num` and `vol_id`, chooses read-only or read-write mode from `file->f_mode`, and calls `ubi_open_volume()`. Release cancels incomplete volume update or atomic LEB change state, frees update buffers, and closes the UBI volume descriptor.

Reads validate that no update is active and no update marker marks the volume damaged, clamp the request to `vol->used_bytes`, allocate a temporary LEB-sized buffer, translate the file offset into `(lnum, offset)`, read through `ubi_eba_read_leb()`, copy to user space, and advance the file position.

Writes split into two modes. Normal write calls are only accepted while a volume update or atomic LEB change is active and feed data to `ubi_more_update_data()` or `ubi_more_leb_change_data()`. Direct writes are allowed only when `vol->direct_writes` is set, the volume is dynamic, and offset/length are aligned to `ubi->min_io_size`; data is written through `ubi_eba_write_leb()`.

Volume ioctls start volume updates, atomic LEB changes, LEB erase/map/unmap/is-mapped operations, direct-write property changes, and ubiblock create/remove operations. Device ioctls require `CAP_SYS_RESOURCE` and validate/copy user requests before calling UBI volume-management APIs. Control ioctls attach MTD devices via `ubi_attach_mtd_dev()` and detach UBI devices via `ubi_detach_mtd_dev()`.

## Dependencies
This file depends on Linux user-copy helpers, capability checks, ioctl dispatch, and dynamic major/minor device registration performed in `build.c`. It calls UBI kernel APIs for volume open/close, EBA I/O, update state machines, volume CRUD, fastmap-triggering notifications, wear-leveling flushes, ubiblock, MTD device lookup, and erase-counter lookup via wear-leveling state.

## Integration Points
- `build.c` registers these file operations and provides major-to-UBI lookup, attach, and detach.
- `eba.c` performs the actual LEB read/write/unmap and atomic-change data writes.
- `upd.c`, `vmt.c`, and related volume-management code implement update, resize, create, remove, rename, and volume-check behavior invoked here.
- `wl.c` and `fastmap-wl.c` provide flush, scrub, and erase-counter state.
- `ubiblock` is controlled through per-volume ioctls.

## Risks
- User-copy and size validation are central; bad alignment or unchecked arithmetic could expose kernel memory or corrupt media. This file uses `copy_from_user()`, `copy_to_user()`, `get_user()`, `put_user()`, `access_ok()`, and overflow checks in the erase-counter path.
- `vol_cdev_read()` contains two consecutive `vfree(tbuf)` calls in the inspected source, which is a double-free risk and should fail dynamic analysis or review if compiled as-is.
- Exclusive-mode transitions rely on correct volume user counters under `volumes_lock`; any mismatched revoke path can leave a volume unavailable or under-protected.
- Direct writes bypass the normal volume update protocol and are gated by `direct_writes`, alignment checks, and dynamic-volume-only checks.
- Rename handling opens multiple volumes and possible target victims; cleanup must close every descriptor in the generated rename list.

## Test/Build Signals
- Build should cover ioctl command definitions from `mtd/ubi-user.h`, compat ioctl support, and capability-gated paths.
- Functional tests should cover volume create/remove/resize/rename, zero-byte update, interrupted update release, atomic LEB change, direct-write property toggling, and read/write across LEB boundaries.
- Negative tests should cover unprivileged ioctls, read-only descriptors, static-volume write rejection, invalid LEB numbers, unaligned direct writes, duplicated rename names/IDs, and erase-counter requests with invalid ranges.
- Sanitizer or debug-kernel tests should specifically catch the duplicate `vfree()` in `vol_cdev_read()`.
