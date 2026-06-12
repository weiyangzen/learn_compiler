# Research: sources/linux/drivers/xen/grant-dma-iommu.c

## Purpose
This file registers a stub IOMMU provider for device-tree nodes compatible with `xen,grant-dma`, so generic IOMMU bindings can describe Xen grant-DMA backend domains.

## Important APIs and Data Structures
`struct grant_dma_iommu_device` stores the platform device and `struct iommu_device`. `grant_dma_iommu_ops` provides only `probe_device`, which returns `-ENODEV` because this driver does not attach real IOMMU domains. The OF match table recognizes `xen,grant-dma`.

## Control Flow
At `subsys_initcall`, `grant_dma_iommu_init()` checks whether a matching DT node exists. If so, it registers a platform driver. Probe allocates driver data and registers an IOMMU device object; remove unregisters it.

## Dependencies
The file depends on Linux IOMMU core APIs, OF matching, and platform-driver infrastructure.

## Integration Points
`grant-dma-ops.c` parses `iommus` or `iommu-map` properties that point to `xen,grant-dma` nodes and reads the backend domain ID from the IOMMU argument. This stub lets those bindings exist without implementing translation hardware.

## Risks
The driver intentionally rejects normal device probing, so consumers must not expect real IOMMU attachment. If no matching node exists, no platform driver is registered. Binding correctness depends on the DT node using exactly one IOMMU cell as expected by `grant-dma-ops.c`.

## Test and Build Signals
Build signals include `CONFIG_IOMMU_API`, OF support, and platform driver support. Runtime signals include platform driver registration only when a `xen,grant-dma` node is present and successful `iommu_device_register()` during probe.
