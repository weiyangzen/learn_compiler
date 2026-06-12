# Research: sources/linux/drivers/dax/kmem.c

## Purpose

This file is the `dax_kmem` driver that converts devdax ranges into hotplugged System RAM. It aligns devdax ranges to memory-block boundaries, assigns them to memory tiers, reserves resources, and calls the memory-hotplug APIs to add or remove the memory from the kernel’s normal RAM pool.

## Important APIs/Data Structures

- `dax_kmem_range()` computes a hotplug-safe aligned range for one devdax mapping.
- `dev_dax_kmem_probe()` is the main bind path that computes total aligned capacity, allocates memory-tier state, reserves resources, and calls `add_memory_driver_managed()`.
- `dev_dax_kmem_remove()` handles teardown, with separate implementations depending on `CONFIG_MEMORY_HOTREMOVE`.
- `struct dax_kmem_data` stores the reserved resources and memory-group id required for later removal.
- `struct dax_device_driver device_dax_kmem_driver` registers type `DAXDRV_KMEM_TYPE`.

## Control Flow

- Probe validates that the target NUMA node is sane, computes or allocates an abstract memory distance, and finds/creates a `memory_dev_type`.
- It aligns each range to memory-block boundaries, warns if truncation occurs, registers a static memory group, reserves each aligned iomem span, and hotplugs it as driver-managed System RAM.
- On remove, it attempts `remove_memory()` for each aligned range, tears down resources for successfully removed spans, and retains memory-tier state if any hotremove fails.

## Dependencies

- DAX core plus MM hotplug, memory tiers, memory groups, memremap, and resource management.

## Integration Points

- Consumes devdax devices created by PMEM, HMEM, or CXL DAX producers when the administrator rebinds them from `device_dax` or `fsdev_dax` to `dax_kmem`.
- Feeds the generic memory-hotplug subsystem rather than exposing a character or fs-dax interface.

## Risks

- Alignment can discard capacity; the driver warns about truncation but still changes the usable layout.
- Hotremove is best-effort. If memory blocks are not offlined, device unbind still succeeds and the file intentionally leaves some state around until reboot.
- NUMA and memory-tier metadata directly affect allocator behavior, so bad target-node information degrades system performance rather than just this driver.

## Test/Build Signals

- Build signal: requires `CONFIG_MEMORY_HOTPLUG` and links against memory-tier and hotplug APIs.
- Runtime signal: successful memory addition to `System RAM`, correct NUMA placement, and predictable failure reporting when hotremove cannot proceed validate the implementation.

