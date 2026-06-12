# Research: sources/linux/drivers/mtd/ubi/gluebi.c

## Purpose
`gluebi.c` implements an MTD emulation layer over UBI volumes. It creates fake `MTD_UBIVOLUME` devices so legacy MTD-oriented software can read, write, and erase UBI volumes through the MTD API.

## Important APIs and Data Structures
- `struct gluebi_device` wraps an emulated `struct mtd_info`, reference count, UBI volume descriptor, UBI number, volume ID, and global list node.
- `gluebi_devices` stores all active emulated MTD devices and is protected by `devices_mutex`.
- `gluebi_get_device()` and `gluebi_put_device()` implement MTD open/close reference handling and lazily open/close the backing UBI volume.
- `gluebi_read()`, `gluebi_write()`, and `gluebi_erase()` implement the MTD operation callbacks on top of UBI LEB APIs.
- `gluebi_create()`, `gluebi_remove()`, `gluebi_updated()`, and `gluebi_resized()` respond to UBI volume notifier events.
- `gluebi_notify()` registers as a `struct notifier_block` through `ubi_register_volume_notifier()`.

## Control Flow
Module initialization registers the notifier. When UBI reports `UBI_VOLUME_ADDED`, `gluebi_create()` allocates a `gluebi_device`, duplicates the volume name into `mtd->name`, sets MTD type/flags/geometry/callbacks, derives MTD size from dynamic volume capacity or static used bytes, registers the MTD device, and adds it to `gluebi_devices`.

Opening the emulated MTD device calls `gluebi_get_device()`. The first opener opens the underlying UBI volume read-only or read-write depending on `MTD_WRITEABLE`; later openers only increment `refcnt` because MTD does not model UBI reader/writer/exclusive modes. Last close calls `ubi_close_volume()`.

Reads and writes translate absolute MTD offsets into LEB number and offset using `mtd->erasesize` as the UBI usable LEB size. Reads loop through `ubi_read()`. Writes require offset and length alignment to `mtd->writesize` and loop through `ubi_leb_write()`.

Erase validates write-size alignment, unmaps all but the final LEB with `ubi_leb_unmap()`, then calls `ubi_leb_erase()` for the last LEB so the synchronous MTD erase contract waits for physical erase completion. Remove/update/resize notifications find the matching gluebi device, unregister or resize it, and free resources when appropriate.

## Dependencies
This file depends on public UBI volume APIs from `<linux/mtd/ubi.h>`, MTD core registration and operation callbacks, Linux lists/mutexes, and UBI media constants. It intentionally does not include the full internal `ubi.h`; it is a compatibility layer at the UBI public API boundary.

## Integration Points
- `build.c` and volume-management code emit notifier events consumed here.
- `ubi_register_volume_notifier()` with replay flag `0` lets gluebi receive existing volume additions on module load and future changes.
- Legacy MTD consumers interact with the emulated devices through the normal MTD core rather than direct UBI character devices.
- Static volume updates and volume resizes adjust `mtd->size` so MTD reads do not extend past valid static data.

## Risks
- MTD supports multiple simultaneous users without UBI's open-mode distinctions; gluebi collapses all openers into one backing UBI descriptor, so exclusivity semantics are weaker than direct UBI use.
- Removing a gluebi device fails with `-EBUSY` while referenced; notifier callers ignore the return value, so busy removal behavior depends on upper-layer lifecycle expectations.
- The inspected source has a duplicated `goto out_err;` in `gluebi_erase()`, which appears unreachable but should be caught by review or compiler diagnostics depending on exact syntax context.
- Write and erase alignment are enforced against `writesize`, while erase count uses `erasesize`; malformed requests near the end of a volume rely on MTD core bounds checking.
- `gluebi_resized()` sets `mtd.size = vi->used_bytes` for all volume types, whereas creation uses full capacity for dynamic volumes; this difference is worth validating against expected resize semantics.

## Test/Build Signals
- Build should cover `CONFIG_MTD_UBI_GLUEBI` or equivalent module selection with UBI public headers available.
- Functional tests should create dynamic and static UBI volumes and verify matching MTD devices, names, geometry, read/write, erase, update, resize, and removal.
- Concurrency tests should open the MTD device multiple times, remove or resize the backing volume, and verify reference-counted behavior.
- Compatibility tests should run representative legacy MTD tools on gluebi devices and compare data against direct UBI reads.
