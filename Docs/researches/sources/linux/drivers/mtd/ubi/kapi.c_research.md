# Research: sources/linux/drivers/mtd/ubi/kapi.c

## Purpose

`kapi.c` implements UBI's exported kernel API for other kernel subsystems and modules. It exposes device and volume information, volume open/close by number, name, or path, logical eraseblock read/write/change/map/unmap helpers, synchronization, and the volume notifier registration API.

## Important APIs And Data Structures

- `ubi_do_get_device_info()` / `ubi_get_device_info()` populate `struct ubi_device_info`.
- `ubi_do_get_volume_info()` / `ubi_get_volume_info()` populate `struct ubi_volume_info` from a `struct ubi_volume`.
- `ubi_open_volume()`, `ubi_open_volume_nm()`, and `ubi_open_volume_path()` return `struct ubi_volume_desc` with a mode (`UBI_READONLY`, `UBI_READWRITE`, `UBI_EXCLUSIVE`, or `UBI_METAONLY`).
- `ubi_close_volume()` reverses open-mode accounting and releases module, device, and volume references.
- `ubi_leb_read()`, `ubi_leb_read_sg()`, `ubi_leb_write()`, `ubi_leb_change()`, `ubi_leb_erase()`, `ubi_leb_unmap()`, `ubi_leb_map()`, and `ubi_is_mapped()` are the LEB-level API backed by EBA and WL.
- `ubi_register_volume_notifier()` and `ubi_unregister_volume_notifier()` manage the global `BLOCKING_NOTIFIER_HEAD(ubi_notifiers)`.

## Control Flow

Open flow validates the UBI number and mode, gets a device reference with `ubi_get_device()`, allocates a descriptor, pins the module, then updates volume reader/writer/exclusive/metaonly counters under `ubi->volumes_lock`. On first open of a static volume, it serializes through `ubi->ckvol_mutex` and runs `ubi_check_volume()` unless `skip_check` is set.

Read calls first run `leb_read_sanity_check()`, which rejects invalid LEB ranges, offsets, static-volume tail overreads, and volumes with an update marker. Valid reads delegate to `ubi_eba_read_leb()` or `ubi_eba_read_leb_sg()`; ECC-style errors on static volumes mark the volume corrupted.

Write/change/erase/unmap/map calls enforce open mode, volume type, LEB bounds, minimum-I/O alignment, and update-marker state before delegating to EBA or WL. Erase uses `ubi_eba_unmap_leb()` followed by `ubi_wl_flush()` for synchronous physical erasure. Map writes an empty LEB through `ubi_eba_write_leb()` after verifying it is not already mapped.

Notifier registration installs the blocking notifier and, unless requested otherwise, enumerates already-present volumes while holding `ubi_devices_mutex`.

## Dependencies

This file depends on device lifetime helpers from `build.c` (`ubi_get_device`, `ubi_put_device`, major mapping, volume enumeration), EBA APIs for logical mapping and I/O, WL flushing for erase semantics, `misc.c` for static volume checking, Linux module references, path/stat helpers, and the global notifier chain.

## Integration Points

External kernel clients use these exported symbols to consume UBI volumes without touching internal EBA or WL state. Character-device ioctl paths in other UBI files call the same helpers for volume operations. `nvmem.c` registers as a notifier client and uses `ubi_open_volume()` plus read helpers. Static-volume integrity state (`vol->checked`, `vol->corrupted`, `vol->upd_marker`) integrates with attach and update logic.

## Risks

Open-mode counters and reference accounting must stay balanced across all error paths. The API forbids using UBI APIs from notifier callbacks, but this is contractual rather than mechanically enforced here. `ubi_get_num_by_path()` assumes UBI volume minors are encoded as `vol_id + 1`, so major/minor mapping changes would break path open. Static volume checks may be expensive because first open can read the entire volume.

## Test/Build Signals

Build signals include exported-symbol resolution for in-kernel UBI users. Runtime tests should cover concurrent read-only opens, exclusive-open rejection, read-write rejection on static volumes, first-open static CRC verification, interrupted-update `-EBADF` behavior, path/name open variants, notifier enumeration of existing volumes, and LEB map/unmap/erase persistence across detach/attach.
