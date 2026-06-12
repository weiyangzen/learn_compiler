# Research: sources/linux/drivers/mtd/ubi/vmt.c

## Purpose

`vmt.c` implements live UBI volume management: create, remove, resize, rename, add discovered volumes to the device model, free volumes during detach, and expose per-volume sysfs attributes. It coordinates in-memory `struct ubi_volume` state with EBA tables, on-flash volume table updates, character devices, sysfs device registration, and volume notifications.

## Important APIs And Data Structures

- `ubi_create_volume()` creates a new user volume from `struct ubi_mkvol_req`.
- `ubi_remove_volume()` removes an exclusively opened volume and optionally skips volume-table changes for rename/remove batches.
- `ubi_resize_volume()` grows or shrinks a volume and swaps EBA tables.
- `ubi_rename_volumes()` applies a batch of renames/removals after `ubi_vtbl_rename_volumes()`.
- `ubi_add_volume()` registers an existing volume discovered at attach.
- `ubi_free_volume()` unregisters a volume during detach.
- Sysfs attributes expose reserved EBs, type, name, corruption state, alignment, usable EB size, data bytes, and update marker.
- `vol_release()` frees the EBA table, fastmap checkmap, and volume object.

## Control Flow

Create flow allocates and initializes a volume device, picks an automatic ID if requested, checks ID/name uniqueness under `ubi->volumes_lock`, computes `reserved_pebs` from requested bytes and alignment, reserves PEB accounting, flushes stale erase work for the same volume ID, creates an EBA table, publishes the volume in `ubi->volumes`, registers the cdev/device, writes the volume table record, sends `UBI_VOLUME_ADDED`, and runs debug self-checks. Error paths unwind registration and accounting.

Remove flow requires exclusive mode and read-write device state. It rejects busy sysfs readers, marks the volume dead before notifications, removes it from `ubi->volumes`, optionally clears the volume table record, unmaps all LEBs, deletes cdev/device state, returns reserved PEBs, updates bad-block reserve accounting, and emits shutdown/removed notifications.

Resize flow allocates a replacement EBA table, rejects shrinking static volumes below used data, checks refcount, adjusts PEB accounting, copies old EBA mappings, unmaps truncated LEBs on shrink, flushes WL work after shrink, updates the volume table record, updates dynamic-volume used-size fields, destroys the old table, and notifies resize.

Rename flow updates on-flash records first through `vtbl.c`, then removes or renames live volumes and emits notifications. Sysfs show methods briefly take a refcount under `volumes_lock` and return `-ENODEV` if removal has started.

## Dependencies

This file depends on Linux device/cdev/sysfs infrastructure, firmware node helpers, EBA table creation/copy/destroy/replace and unmap, WL flush, volume table mutation from `vtbl.c`, reserve accounting from `misc.c`, fastmap checkmap cleanup, UBI notifier emission, and shared `struct ubi_device` locking.

## Integration Points

It is called by user-control paths for create/remove/resize/rename and by attach/build code for registering discovered volumes. `kapi.c` open/close paths consume the volume objects and counters managed here. `nvmem.c` and block support observe volume notifications. `vtbl.c` is the persistent metadata counterpart to this live state.

## Risks

The order of publication is sensitive: a volume is added to `ubi->volumes` before sysfs/cdev registration so sysfs readers and openers can find it, but error paths must remove it cleanly. Removal has a dead flag and refcount race with sysfs reads. Resize rollback must restore EBA table pointers and PEB accounting correctly after failures. Creating or shrinking volumes while pending erases exist can cause attach-time inconsistencies unless WL flushes complete.

## Test/Build Signals

Runtime coverage should include create with automatic and explicit IDs, duplicate name rejection, insufficient space, remove while sysfs is reading, static-volume shrink rejection, dynamic grow/shrink persistence, batch rename/remove behavior, notification ordering, and attach/detach registration cleanup. Build signals include sysfs attribute group and cdev/device APIs compiling with current kernel interfaces.
