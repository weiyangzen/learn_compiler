# Research: sources/linux/drivers/gpu/drm/drm_auth.c

## Purpose
`drm_auth.c` implements DRM master ownership and legacy authentication for primary device nodes. It tracks which file owns the current device master, manages per-master authentication magic values, supports SET_MASTER and DROP_MASTER ioctls, coordinates lease restrictions, and provides reference management for `struct drm_master`.

## Important APIs/Data Structures
- `struct drm_master` owns a reference count, `magic_map`, device pointer, lease lists, lease IDRs, and optional unique string.
- `drm_is_current_master()` checks whether a file is a master and its lease owner matches the device current master.
- `drm_getmagic()` allocates or returns a file's authentication magic in the current master magic IDR.
- `drm_authmagic()` authenticates the file referenced by a magic value and removes that magic from the IDR.
- `drm_master_create()`, `drm_master_get()`, `drm_file_get_master()`, `drm_master_put()`, and `drm_master_destroy()` implement master lifetime.
- `drm_setmaster_ioctl()`, `drm_dropmaster_ioctl()`, `drm_master_open()`, and `drm_master_release()` implement current-master transitions for file open, ioctl, and release paths.
- `drm_master_internal_acquire()` and `drm_master_internal_release()` allow internal clients to reserve the master mutex when no userspace master exists.

## Control Flow
On primary-node open, `drm_master_open()` either creates a new master and makes the file current master when the device has none, or attaches the file to the current master. SET_MASTER first checks permission through `drm_master_check_perm()`, rejects requests when another current master exists, creates a master for files that have not been master before, blocks lessees from becoming real current master, and calls driver `master_set` if installed. DROP_MASTER performs the same permission check, verifies the caller is current master, rejects lessees, calls driver `master_drop`, and releases `dev->master`.

Magic authentication is guarded by `dev->master_mutex`. GETMAGIC lazily allocates an IDR entry for the file and stores it in `file_priv->magic`. AUTHMAGIC finds that entry in the caller's master map, marks the target file authenticated, and replaces the IDR entry with `NULL` so the magic cannot be reused. On file release, the magic is removed, current master is dropped if owned by the file, leases are revoked for real masters on modeset devices, and the file's master reference is released.

## Dependencies
The file depends on DRM auth, driver, file, lease, and print interfaces, Linux slab allocation, IDR management through fields on `struct drm_master`, capability checks through `capable(CAP_SYS_ADMIN)`, task identity through `task_tgid(current)`, and locking through `master_mutex` plus `master_lookup_lock`.

## Integration Points
DRM ioctl dispatch calls GETMAGIC, AUTHMAGIC, SET_MASTER, and DROP_MASTER handlers from this file. Mode-setting authorization relies on `drm_is_current_master()` for DRM_MASTER ioctls. Driver callbacks `master_set` and `master_drop` are invoked when current master changes. Lease management is integrated through `drm_lease_owner()`, lessee checks, lease revocation, and lease destruction. Internal DRM clients use the internal acquire/release pair when they need to operate only while no userspace master is active.

## Risks
Master state is protected by two locks with different scopes, so callers must respect the locking assertions around `drm_is_current_master_locked()`. Permission logic intentionally allows a process that previously was master to set/drop master without `CAP_SYS_ADMIN`, but still blocks arbitrary DROP_MASTER to avoid disrupting an arbitrator. Lessees are deliberately prevented from becoming or dropping the real master. Magic IDs are legacy but security-sensitive because stale or reusable magic values would incorrectly authenticate clients. Release ordering matters because lease revocation and master reference drops depend on the file's master pointer remaining valid.

## Test/Build Signals
Build signals include DRM core compilation with lease and auth support. Runtime coverage should include first primary open becoming master, subsequent opens sharing the current master, GETMAGIC/AUTHMAGIC success and invalid magic failure, SET_MASTER returning `-EBUSY` when another master exists, DROP_MASTER failure for non-current files, rootless set/drop by a process that was master, lease-holder rejection, release-time master drop, lease revocation, and internal acquire failure when userspace already owns master.
