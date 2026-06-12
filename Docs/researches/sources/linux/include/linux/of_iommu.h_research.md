# Research: sources/linux/include/linux/of_iommu.h

## Purpose
Declares the OF entry points for configuring IOMMU relationships from Device Tree.

## Important APIs/data structures
APIs are `of_iommu_configure` for configuring a device's IOMMU based on a master node and optional ID, and `of_get_dma_window` for decoding DMA window properties.

## Control flow
During device setup, callers pass the device and DT node into OF IOMMU configuration, which resolves IOMMU phandles and stream IDs; DMA window helper decodes bus address, CPU address, and size from indexed cells.

## Dependencies
Depends on `struct device`, `device_node`, endian cells, and `CONFIG_OF_IOMMU` / OF-related configuration.

## Integration points
Integrates DT IOMMU bindings with the generic IOMMU and DMA configuration path.

## Risks
Wrong stream IDs or DMA window cell counts can isolate devices from memory or map the wrong aperture. Stub builds must be treated as no IOMMU configuration.

## Test/build signals
Build signals are device setup code compiling with or without OF IOMMU. Runtime signals include attached IOMMU groups/domains and DMA windows matching DT.
