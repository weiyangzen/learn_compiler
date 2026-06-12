# Research: sources/linux/drivers/dax/cxl.c

## Purpose

This file binds CXL DAX-region devices to the generic DAX bus. It turns a `struct cxl_dax_region` published by the CXL subsystem into a `dax_region` and a `dev_dax` instance that can later be consumed directly or converted to System RAM via `dax_kmem`.

## Important APIs/Data Structures

- `cxl_dax_region_probe()` is the only probe path.
- It consumes `struct cxl_dax_region` and `struct cxl_region` from the CXL core and produces DAX objects with `alloc_dax_region()` and `devm_create_dev_dax()`.
- `struct cxl_driver cxl_dax_region_driver` binds to `CXL_DEVICE_DAX_REGION`.

## Control Flow

- Module init queues a work item instead of registering immediately. The deferred `cxl_dax_region_driver_register()` first flushes pending HMEM work with `dax_hmem_flush_work()` to reduce races over who should claim soft-reserved ranges.
- Probe derives the NUMA node from the region address, allocates a dax region marked with `IORESOURCE_DAX_KMEM`, and creates a single `dev_dax` with `memmap_on_memory = true`.
- Module exit flushes the pending registration work and unregisters the CXL DAX driver.

## Dependencies

- Generic DAX APIs from `bus.h`.
- CXL topology and region declarations from `../cxl/cxl.h`.
- HMEM coordination from `dax_hmem_flush_work()`.

## Integration Points

- Binds the CXL core’s `CXL_DEVICE_DAX_REGION` objects into the DAX subsystem.
- Hands created devices to `device.c`, `fsdev.c`, or `kmem.c` depending on later binding choices.

## Risks

- The explicit startup race with HMEM is significant; dropping the deferred registration and flush would let both subsystems compete for the same address ranges.
- NUMA-node derivation falls back between multiple helpers, so platform NUMA metadata quality affects downstream memory-tier behavior.

## Test/Build Signals

- Build signal: depends on both `CONFIG_CXL_*` support and the DAX bus core.
- Runtime signal: appearance of devdax devices for CXL RAM regions after CXL region enumeration indicates successful handoff from CXL to DAX.

