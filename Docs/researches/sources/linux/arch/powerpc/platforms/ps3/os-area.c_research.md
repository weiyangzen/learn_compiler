# Research: sources/linux/arch/powerpc/platforms/ps3/os-area.c

## Purpose
This file manages the PS3 "Other OS" flash area and the mirrored boot-time copy of that data. It extracts persistent parameters such as `rtc_diff` and AV mode, publishes them into the device tree, exposes accessors for runtime code, and asynchronously writes database updates back to flash.

## Important APIs/Data Structures
- `struct os_area_header`, `struct os_area_params`, and `struct os_area_db` describe the on-flash layout.
- `saved_params` is the in-memory cache of the values Linux actually uses.
- `ps3_os_area_flash_register()` installs the backend flash read/write operations.
- `ps3_os_area_save_params()` reads the boot-time mirror supplied by the hypervisor.
- `ps3_os_area_init()` publishes or recovers values from the device tree.
- `ps3_os_area_get_rtc_diff()`, `ps3_os_area_set_rtc_diff()`, and `ps3_os_area_get_av_multi_out()` are exported accessors.

## Control Flow
Early in boot, `ps3_os_area_save_params()` queries the repository for the boot-data mirror address and size, validates the header, interprets the parameter and shared-database segments, and populates `saved_params`. For `rtc_diff` it prefers the Linux-owned database entry, then the GameOS value, then a fixed 1970-to-2000 fallback. The header is zeroed afterward so later kernels do not reuse stale mirror data accidentally.

Later, `ps3_os_area_init()` makes sure the cached values exist in the live device tree root node, or reads them back from the device tree when running as a second-stage kernel that could not use the original mirror. Runtime updates go through `ps3_os_area_set_rtc_diff()`, which updates the cache and queues an asynchronous work item.

The work handler updates the device-tree property and then calls `update_flash_db()`, which reads flash, verifies or formats the shared DB, writes the Linux `rtc_diff` entry, and stores the DB back through the registered flash backend.

## Dependencies
- PS3 repository boot-data metadata.
- OF property manipulation.
- Workqueue infrastructure.
- A separately registered flash backend implementing `read` and `write`.

## Integration Points
- Supplies timekeeping support through `rtc_diff`.
- Persists Linux-specific settings back into shared flash storage.
- Exports a registration API so the flash storage driver can bind the actual I/O backend.

## Risks
- Second-stage kernels rely on DT properties because the hypervisor mirror is no longer trustworthy; missing DT data degrades to defaults.
- Flash DB verification failure triggers reformatting, which preserves Linux progress but may discard unexpected existing content.
- Asynchronous writes only log warnings on failure, so persistence can silently lag behind in-memory state.

## Test/Build Signals
- Exported symbols indicate external consumers for both the flash backend registration and the saved-parameter accessors.
- The runtime workqueue writeback path is a strong clue that the setter may be called from interrupt-sensitive contexts.
- The file contains numerous structure-layout assumptions and `BUILD_BUG_ON` checks for the database format.
