# Research: sources/linux/drivers/iommu/of_iommu.c

## Purpose

This file provides common Open Firmware/device-tree helpers for IOMMU configuration. It translates `iommus` and `iommu-map` properties into IOMMU fwspecs, handles PCI DMA aliases and ATS flags, invokes provider `.of_xlate()` callbacks, and builds reserved IOVA region lists from device-tree reserved-memory bindings.

## Important APIs/Data Structures

- `of_iommu_configure()` is the primary exported configuration function for a device and master node.
- `of_iommu_xlate()` initializes the device fwspec, resolves provider `iommu_ops`, pins the provider module, and calls `.of_xlate()`.
- `of_iommu_configure_dev_id()` handles `iommu-map` translation for explicit IDs, while `of_iommu_configure_dev()` walks `iommus` phandles.
- `struct of_pci_iommu_alias_info` carries device and OF node state during PCI alias iteration.
- `of_iommu_get_resv_regions()` is exported for IOMMU drivers implementing `.get_resv_regions()`.

## Control Flow

`of_iommu_configure()` serializes against IOMMU probing, skips devices that already have an fwspec, remembers whether `dev->iommu` existed, and then chooses the PCI or non-PCI path. PCI devices request ACS and configure each DMA alias through `iommu-map`; non-PCI devices either translate an explicit ID or walk `iommus` phandles. On errors it frees fwspec/IOMMU state depending on whether the device already had IOMMU state. If configuration succeeds outside the normal probe-device path, it calls `iommu_probe_device()` to simulate bus probing.

Reserved-region handling walks `memory-region` phandles, optionally parses the physical `reg`, then scans `iommu-addresses` entries. Entries matching the device node are translated into IOVA and length, assigned cacheable protection when the device is coherent, classified as direct or reserved, and appended as `iommu_resv_region` objects.

## Dependencies

The file depends on OF core APIs, OF address translation, OF PCI helpers, PCI DMA alias iteration, IOMMU core internals, module ownership, reserved-memory bindings, and optional Freescale MC headers. It uses the shared `iommu_probe_device_lock` from `iommu-priv.h`.

## Integration Points

Bus and OF DMA setup code call `of_iommu_configure()` while creating devices. IOMMU provider drivers supply `.of_xlate()` implementations that interpret provider-specific phandle arguments. IOMMU drivers can call `of_iommu_get_resv_regions()` from their reserved-region callback to honor `memory-region` and `iommu-addresses` properties.

## Risks

The helper intentionally does not walk parent nodes looking for inherited IOMMUs. Error cleanup must distinguish pre-existing `dev->iommu` state from state allocated during this call. Provider lookup assumes `iommu_ops_from_fwnode()` returns usable ops; missing `.of_xlate()` yields `-ENODEV`. Reserved-region parsing must handle absent `reg`, zero lengths, non-direct mappings, and malformed phandle data.

## Test/Build Signals

Build coverage requires OF and IOMMU core support, with PCI paths compiled when PCI is enabled. Runtime signals include devices receiving correct fwspec IDs, PCI aliases mapping through `iommu-map`, ATS flags set from `ats-supported`, clean `-EPROBE_DEFER` handling, and reserved IOVA regions visible to drivers using the helper.
