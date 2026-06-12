# Research: sources/linux/drivers/dax/dax-private.h

## Purpose

This header contains private shared definitions for the DAX core implementation files. It describes dax regions, per-range mapping objects, devdax instances, and internal helpers that are not meant to be part of the public DAX API.

## Important APIs/Data Structures

- `struct dax_region` tracks a physical address range, its alignment, target NUMA node, allocation resource tree, and bookkeeping for seed and youngest devices.
- `struct dax_mapping` models a sysfs child representing one range within a devdax device.
- `struct dev_dax_range` records `pgoff`, physical range, and the corresponding mapping object.
- `struct dev_dax` is the central runtime object for a devdax instance, including the parent region, `dax_device`, pgmap, alignment, memmap policy, and range array.
- Internal helpers such as `inode_dax()`, `dax_inode()`, `dax_bus_init()`, `run_dax()`, `dax_pgoff_to_phys()`, and `dax_align_valid()` are used across `super.c`, `bus.c`, and the binding drivers.

## Control Flow

This header enables the common DAX lifecycle: `super.c` allocates the generic `dax_device`, `bus.c` wraps it in `struct dev_dax` and registers sysfs and range objects, and frontend drivers such as `device.c`, `fsdev.c`, and `kmem.c` use the declared fields to probe, map, or hotplug the underlying memory.

## Dependencies

- Device core, cdev, idr/ida, and generic kernel memory-management types.

## Integration Points

- Shared directly by `bus.c`, `device.c`, `fsdev.c`, `kmem.c`, and `super.c`.
- Its object layout is also indirectly assumed by PMEM, HMEM, and CXL-backed DAX producers.

## Risks

- These are internal structures with many lifetime edges; altering a field contract here can break cleanup, sysfs mapping exposure, or address translation in multiple files at once.
- Alignment validation is architecture-sensitive because it consults hugepage capability, so the helper semantics matter for both mmap correctness and region reconfiguration policy.

## Test/Build Signals

- Build signal: all DAX core sources must compile against the same private object layout.
- Runtime signal: correct sysfs mapping children, stable `pgoff` translation, and successful binding of different DAX frontend drivers rely on this header’s definitions.

