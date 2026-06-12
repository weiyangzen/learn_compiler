# Research: sources/linux/drivers/xen/arm-device.c

## Purpose
This file maps and unmaps MMIO resources for platform and AMBA devices into a Xen ARM Dom0 physical map. It lets Dom0 access device MMIO described by ACPI by issuing Xen add/remove physmap hypercalls as devices appear and disappear.

## Important APIs/data structures
Core helpers are `xen_map_device_mmio()` and `xen_unmap_device_mmio()`. They use `xen_add_to_physmap_range` and `xen_remove_from_physmap` with `XENMAPSPACE_dev_mmio`. Bus notifiers are registered for `platform_bus_type` and, when `CONFIG_ARM_AMBA` is enabled, `amba_bustype`.

## Control flow
At arch init, notifier registration runs only for Xen initial domain with ACPI enabled. On `BUS_NOTIFY_ADD_DEVICE`, the notifier walks memory resources, creates arrays of guest PFNs, Xen indexes, and error slots, and asks Xen to map each resource range 1:1. On deletion, it removes each mapped PFN from the physmap. If mapping fails partway, previously mapped resources are unmapped.

## Dependencies
It depends on Xen ARM hypercalls, Xen page conversion macros, platform and AMBA bus notifiers, ACPI state, and resource descriptors.

## Integration points
Platform and AMBA device enumeration triggers the mapping automatically before drivers access MMIO. Xen memory management enforces the actual Dom0 device-memory mapping.

## Risks
Resource size is rounded to Xen pages, so partial-page mappings must not collide with unrelated resources. Allocation scales with resource size and may fail for large MMIO windows. Error cleanup unmaps only resources processed before the failed index. The notifier is ACPI-gated, so non-ACPI enumeration uses a different path or receives no mapping here.

## Test/build signals
Build on ARM64 Xen Dom0 with ACPI and optional AMBA. Runtime tests should add/remove platform and AMBA devices with one-page, multi-page, and non-memory resources; inject allocation or hypercall failures; and verify MMIO access works after mapping and fails cleanly after unmap.
