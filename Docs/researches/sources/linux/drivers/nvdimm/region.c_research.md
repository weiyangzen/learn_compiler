# Research: sources/linux/drivers/nvdimm/region.c

## Purpose
`region.c` is the NVDIMM region driver. It activates regions, initializes badblocks, discovers/registers namespaces, creates seed devices, and propagates region notifications to child devices.

## Important APIs/Data Structures
- `nd_region_driver` binds PMEM and BLK region device types.
- `nd_region_probe()` activates the region and registers namespaces.
- `nd_region_remove()` unregisters child devices and clears seed pointers.
- `nd_region_notify()` handles poison revalidation and forwards events to children.

## Control Flow
Probe calls `nd_region_activate()`, initializes region badblocks, populates badblock state across the resource range, registers namespaces, records active/total namespace counts, and creates BTT/PFN/DAX seeds. Remove unregisters children, clears seeds under the bus lock, drops sysfs badblocks state, and invalidates CPU caches if supported. Notifications refresh region badblocks for memory regions and then call `nd_device_notify()` on all children.

## Dependencies
The file depends on libnvdimm driver registration, `region_devs.c` activation helpers, namespace registration helpers, badblocks, memregion/cache invalidation, and seed creation functions for BTT/PFN/DAX.

## Integration Points
Region devices are created by providers such as OF pmem, virtio pmem, ramdax, ACPI, or e820. Namespace, BTT, PFN, DAX, and pmem drivers depend on this region driver to create discoverable children and seeds.

## Risks
Partial namespace registration is intentionally tolerated, so userspace must consult `<region>/namespaces` for incomplete discovery. Removal assumes device-lock context to avoid notify races. Cache invalidation on disabled regions matters for security erase semantics on bare-metal NVDIMMs.

## Test/Build Signals
Signals include successful `nd_region_init()`, region probe creating namespace and seed devices, badblocks sysfs availability, notification-driven poison revalidation, and child cleanup during region disable/remove.
