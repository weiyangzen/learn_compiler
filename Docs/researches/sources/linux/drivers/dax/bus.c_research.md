# Research: sources/linux/drivers/dax/bus.c

## Purpose

This file implements the DAX bus core. It registers the `dax` bus, manages dax regions and devdax instances, exposes region and device sysfs controls for creation/resizing/mapping, allocates ids and range resources, and provides the common registration path used by the concrete DAX drivers.

## Important APIs/Data Structures

- Global coordination uses `dax_bus_lock`, `dax_region_rwsem`, `dax_dev_rwsem`, and the top-level `dax_regions` resource tree.
- Region and device construction centers on `alloc_dax_region()`, `devm_create_dev_dax()`, `__devm_create_dev_dax()`, `alloc_dev_dax_range()`, and `alloc_dev_dax_id()`.
- The DAX bus interface is implemented by `dax_bus_probe()`, `dax_bus_remove()`, `dax_bus_match()`, and `__dax_driver_register()`.
- Sysfs control paths such as `create_store()`, `delete_store()`, `size_store()`, `mapping_store()`, `align_store()`, and `memmap_on_memory_store()` are the operational surface for dynamic devdax reconfiguration.
- `kill_dev_dax()` and `dax_pgoff_to_phys()` are exported helpers consumed by the binding drivers.

## Control Flow

- `dax_bus_init()` registers the bus, after which DAX drivers register themselves with `__dax_driver_register()`.
- Region owners call `alloc_dax_region()`, which installs region sysfs groups and a managed cleanup action.
- `devm_create_dev_dax()` allocates a `dev_dax`, assigns an id, reserves a range from the region, creates a `dax_device`, adds the Linux device, and registers per-range mapping children.
- When a DAX driver binds, `dax_bus_probe()` verifies that the device has a usable size and id, invokes the driver-specific `probe`, and on success updates dynamic-region seed tracking.
- Reconfiguration through sysfs can create new seed devices, delete empty dynamic devices, grow or shrink ranges, add explicit mappings, change alignment, or toggle `memmap_on_memory`, all under the region/device rwsems.

## Dependencies

- Device core, resource management, xarrays/ida, `memremap`, `dax.h`, sysfs, and MM alignment helpers.
- Private DAX object definitions from `dax-private.h` and public declarations from `bus.h`.

## Integration Points

- `device.c`, `fsdev.c`, `kmem.c`, `pmem.c`, `hmem/*`, and `cxl.c` all rely on this file to publish a `dev_dax` and to mediate driver binding.
- Userspace interacts through the `dax` bus sysfs hierarchy for dynamic-region management.

## Risks

- The file combines topology lifetime, resource allocation, and userspace-driven reconfiguration, so lock ordering and cleanup sequencing are critical.
- Dynamic reconfiguration assumes pgmap state is cleared on kill and that only the last range can be adjusted in place; regressions here can create stale mappings or inconsistent pgoff ordering.
- Static and dynamic regions intentionally differ in behavior; exposing the wrong sysfs operations on static ranges would be a user-visible correctness bug.

## Test/Build Signals

- Build signal: all DAX frontend drivers link through this bus implementation and depend on its exported helpers.
- Runtime signal: correct creation of `/sys/bus/dax`, stable `dax_region` attributes, creation/deletion of `daxN.M` devices, and correct range/mapping child devices are the main validation points.

