# Research: sources/linux/drivers/iommu/iommu-sysfs.c

## Purpose
This file provides the sysfs class support for IOMMU hardware instances. It registers a global `iommu` class and gives each `struct iommu_device` a `struct device` representation with a common `devices` attribute group. It also creates bidirectional sysfs links between an IOMMU device and endpoint devices managed by that IOMMU.

## Important APIs and Data Structures
- `iommu_class`: class named `iommu`, with `release_device()` and default `devices` group.
- `iommu_device_sysfs_add()`: allocates and registers `iommu->dev`, assigns parent, class, driver data, optional groups, and formatted kobject name.
- `iommu_device_sysfs_remove()`: unregisters and clears the sysfs device.
- `iommu_device_link()` / `iommu_device_unlink()`: manage links from `/sys/class/iommu/<iommu>/devices/<device>` and from each device back to `iommu`.
- `devices_attr_group`: empty group used as a stable namespace for per-IOMMU managed-device links.

## Control Flow
Class registration happens via `postcore_initcall(iommu_dev_init)`. IOMMU drivers call `iommu_device_sysfs_add()` after preparing a `struct iommu_device`; the function allocates `iommu->dev`, initializes it, sets the class and parent, names the kobject, adds the device, and stores `iommu` as drvdata. On any naming or add failure, `put_device()` runs the class release path. Link creation first adds the endpoint link into the IOMMU `devices` group, then creates the reverse `iommu` link under the endpoint; reverse-link failure rolls back the first link.

## Dependencies
The code depends on Linux device model and sysfs helpers from `<linux/device.h>`, IOMMU types from `<linux/iommu.h>`, initcall ordering from `<linux/init.h>`, and allocation helpers from `<linux/slab.h>`. It is used by the core probe path in `iommu.c`, where devices are linked during IOMMU probing and unlinked during device deinitialization.

## Integration Points
`iommu_device_sysfs_add()` and `iommu_device_sysfs_remove()` are exported GPL symbols for low-level IOMMU drivers. `iommu_device_link()` is called after an IOMMU driver successfully probes a device, and `iommu_device_unlink()` is called during release. The resulting sysfs topology complements IOMMU group sysfs created in `iommu.c`.

## Risks
Failure ordering matters: once `device_initialize()` succeeds, cleanup must use `put_device()` rather than direct free. `iommu_device_link()` must keep both sysfs links consistent, so the rollback path is important. Callers must not call remove on an unadded or already removed `iommu->dev`; the function unconditionally dereferences and unregisters it.

## Test and Build Signals
Build coverage comes from `CONFIG_IOMMU_API` users that link these exported functions. Runtime signals include presence of `/sys/class/iommu`, per-IOMMU `devices` directories, endpoint `iommu` symlinks, and successful cleanup when devices or IOMMU drivers unbind.
