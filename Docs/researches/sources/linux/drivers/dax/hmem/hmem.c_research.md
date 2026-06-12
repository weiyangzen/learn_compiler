# Research: sources/linux/drivers/dax/hmem/hmem.c

## Purpose

This file is the HMEM DAX frontend. It turns soft-reserved resources tracked by `device.c` into `dax_region` and `dev_dax` objects, while coordinating carefully with CXL so that CXL-claimed ranges are not also claimed as generic HMEM.

## Important APIs/Data Structures

- `dax_hmem_probe()` creates a `dax_region` and `dev_dax` for a single `hmem` platform device.
- `__hmem_register_device()` is the low-level constructor for a platform `hmem` child.
- CXL-aware filtering uses `hmem_register_cxl_device()` and `process_defer_work()`.
- `dax_hmem_flush_work()` is exported for `drivers/dax/cxl.c` to coordinate startup ordering.
- Two platform drivers are registered: `dax_hmem_driver` for `hmem` children and `dax_hmem_platform_driver` for the synthetic `hmem_platform` trigger device.

## Control Flow

- Module init optionally requests `cxl_acpi` and `cxl_pci`, allocates an ordered workqueue, and registers both platform drivers.
- The `hmem_platform` probe walks all stored HMEM resources. If a range intersects CXL-described memory and CXL DAX support is enabled, it may defer processing until device probing has settled so CXL gets first claim.
- For non-CXL or unclaimed ranges, `__hmem_register_device()` creates a platform `hmem` child with `memregion_info`.
- When an `hmem` child probes, `dax_hmem_probe()` allocates the DAX region and a devdax instance, optionally leaving the region idle for administrative repartitioning when the `region_idle` module parameter is set.

## Dependencies

- Platform devices, memregion helpers, DAX bus core, and optional CXL topology helpers from `../../cxl/cxl.h`.

## Integration Points

- Consumes the resource registry from `device.c`.
- Coordinates with `drivers/dax/cxl.c` and the broader CXL stack to avoid double-claiming soft-reserved ranges that actually belong to CXL regions.
- Produces devdax devices that later bind to `device.c`, `fsdev.c`, or `kmem.c`.

## Risks

- The deferred CXL-vs-HMEM ownership logic is the central risk; probing too early or skipping the wait would let HMEM consume ranges that CXL should own.
- Administrative `region_idle` mode changes default size/allocation behavior and can surprise code that assumes a ready-to-use devdax immediately appears.

## Test/Build Signals

- Build signal: depends on both DAX HMEM configuration and, optionally, CXL support.
- Runtime signal: soft-reserved ranges should either become `hmem`-backed devdax devices or be explicitly deferred/dropped in favor of CXL, matching the resource ownership rules.

