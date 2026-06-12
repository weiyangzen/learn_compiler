# Research: sources/linux/drivers/accel/amdxdna/amdxdna_sysfs.c

## Purpose
- Exposes a minimal sysfs attribute group for AMD XDNA devices covering the board name, device type, and firmware version.

## Important APIs/Data Structures
- Attribute show functions: `vbnv_show()`, `device_type_show()`, `fw_version_show()`.
- Group lifecycle: `amdxdna_sysfs_init()`, `amdxdna_sysfs_fini()`.
- Attribute group: `amdxdna_attr_group`.

## Control Flow
- Initialization creates a sysfs group under the DRM device object’s kobject.
- Removal deletes the same group during device teardown.
- Each show function reads simple cached fields from `struct amdxdna_dev` without runtime-resuming hardware.

## Dependencies
- Depends on the generic AMD XDNA device state defined in `amdxdna_pci_drv.h`.
- Called from probe and remove paths in `amdxdna_pci_drv.c`.

## Integration Points
- Complements the richer ioctl query path with a few always-available device identity attributes.

## Risks
- Firmware version is only as current as the cached probe-time or runtime-query state; if future backends allow firmware reloads, the attribute may become stale.
- Sysfs group creation failure aborts probe, so even this small feature is on the critical path.

## Test/Build Signals
- Build signals: successful attribute-group compilation and linkage.
- Runtime signals: readable `device_type`, `vbnv`, and `fw_version` files under the device’s sysfs node.
