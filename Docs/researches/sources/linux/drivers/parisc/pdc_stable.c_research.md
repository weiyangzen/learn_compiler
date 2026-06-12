# Research: sources/linux/drivers/parisc/pdc_stable.c

## Purpose
`pdc_stable.c` exposes HP PA-RISC PDC Stable Storage through sysfs. It provides read/write access to firmware boot paths, autoboot/autosearch flags, OS-dependent storage areas, diagnostic/fastsize fields, and stable-storage metadata.

## Important APIs/Data Structures
- `struct pdcspath_entry` caches one firmware path entry, its stable-storage address, corresponding device, rwlock, and kobject.
- `struct pdcspath_attribute` wraps per-path sysfs show/store callbacks.
- `pdcspath_fetch()` reads a path from stable storage and resolves it to a Linux device.
- `pdcspath_store()` writes a cached path back to stable storage.
- Root attributes include `size`, `autoboot`, `autosearch`, `timer`, `osid`, `osdep1`, `diagnostic`, `fastsize`, and `osdep2`.
- Path kobjects cover `primary`, `alternative`, `console`, and `keyboard`.

## Control Flow
Module init queries stable-storage size, rejects machines below the minimum, reads OSID, creates `/sys/firmware/stable`, adds root attributes, creates a `paths` kset, then fetches and registers each path entry with `hwpath` and `layer` files plus a symlink to the resolved device. Read callbacks either return cached path fields or issue targeted PDC stable reads. Write callbacks require `CAP_SYS_ADMIN`, parse user input, update cached fields, call `pdcspath_store()`, and update device symlinks where needed. Module exit unregisters path kobjects and the stable kset.

## Dependencies
The file depends on PA-RISC PDC stable-storage calls, hardware path to device translation helpers, sysfs/kobject/kset infrastructure, Linux capability checks, rwlocks, firmware kobject support, and OS ID string helpers.

## Integration Points
The sysfs tree under firmware exposes firmware boot configuration to userspace tools. Path entries link back into the PA-RISC device tree through `hwpath_to_device()` and `device_to_hwpath()`. `autoboot`, `autosearch`, and `timer` operate on flags stored in the primary boot path entry.

## Risks
Writes can alter firmware boot-critical data; validation is intentionally limited, especially for layer fields. `pdcspath_store()` warns but cannot recover if stable-storage writes fail after mutating data. Some reads trigger PDC calls and can be relatively expensive. OS-dependent writes are allowed only when the stored OSID is Linux, and osdep2 availability depends on stable-storage size.

## Test/Build Signals
Runtime signals include creation of `/sys/firmware/stable`, valid root attributes, populated `paths/*/{hwpath,layer}` files, device symlinks where matching devices exist, capability enforcement on writes, and successful persistence across reboot on real hardware. Build coverage requires PA-RISC firmware and sysfs support.
