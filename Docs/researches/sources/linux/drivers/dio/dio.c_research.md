# Research: sources/linux/drivers/dio/dio.c

## Purpose
Implements HP DIO/DIO-II bus discovery and basic helper services. It scans select codes, identifies installed boards, registers them as devices on a custom bus, and provides low-level address/name lookup helpers.

## Important APIs/data structures
- Global `struct dio_bus dio_bus` with memory resources and bus name.
- Board-name table `struct dioname names[]` plus `dio_getname()`.
- Exported/externally used helpers:
  - `dio_find()`
  - `dio_scodetophysaddr()`
- Initialization entry point: `dio_init()`.
- Device release: `dio_dev_release()`.

## Control flow
`dio_init()` first checks `MACH_IS_HP300`, then registers the bus device, requests the DIO memory resources, and scans all select codes. For each non-hole slot, it derives a physical address, maps DIO-II space when needed, probes the ID byte with `copy_from_kernel_nofault()`, allocates a `struct dio_dev`, fills ID/secondary ID/interrupt level/name/resource fields, prints discovery logs, registers the device, and creates its sysfs files.

`dio_find()` performs an earlier lightweight scan for console-like users before the full bus scan has run. It probes each select code, reads primary and optional secondary IDs, and returns the first matching select code.

`dio_scodetophysaddr()` is pure address translation logic: DIO-II slots map into a larger space with different stride, while invalid or hole select codes return zero.

## Dependencies
- `<linux/dio.h>` macros and types for select code layout, IDs, sizing, and bus/device conversions.
- Kernel device core, resource management, IO mapping, and fault-tolerant probing helpers.
- `dio_create_sysfs_dev_files()` from `dio-sysfs.c`.
- `dio_bus_type` from `dio-driver.c`.

## Integration points
- Creates `struct dio_dev` instances consumed by DIO drivers matched through `dio_bus_type`.
- Publishes device metadata through sysfs.
- Provides early-console oriented discovery before full driver binding.

## Risks
- The code is architecture-specific and assumes HP300 layout and probing semantics.
- Resource requests are not visibly unwound in this file on later failures.
- It uses direct logging and probing loops during boot; failures are mostly tolerated by skipping devices rather than stopping the subsystem.

## Test/build signals
- Build/runtime signal: boot logs should include `Scanning for DIO devices...` and per-board select-code lines on HP300.
- Runtime signal: discovered boards should appear as devices with sysfs attributes created by `dio-sysfs.c`.
- Negative signal: on non-HP300 machines `dio_init()` returns early and the scan should not occur.
