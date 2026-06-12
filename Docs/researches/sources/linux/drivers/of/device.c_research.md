# Research: sources/linux/drivers/of/device.c

## Purpose
`device.c` bridges `struct device` and OF nodes. It provides OF match lookup for devices, DMA configuration from DT, modalias and uevent generation, and OF-derived device bus IDs.

## Important APIs/Data Structures
- `of_match_device()` matches `dev->of_node` against an `of_device_id` table unless the node is reused.
- `of_dma_configure_id()` applies `dma-ranges`, coherent DMA state, IOMMU setup, masks, bus limits, range maps, and restricted DMA pools.
- `of_device_get_match_data()` returns `.data` from the matched table entry.
- `of_device_modalias()`, `of_device_uevent()`, and `of_device_uevent_modalias()` expose OF identity to module autoload and userspace hotplug.
- `of_device_make_bus_id()` derives a stable device name from translated `reg` addresses or parent node names.

## Control Flow
Device matching delegates to `of_match_node()`. DMA configuration first avoids replacing an existing `dev->dma_range_map`, then finds the DMA parent, reads `dma-ranges`, and determines the highest DMA address. It ensures a DMA mask exists, clamps coherent and streaming masks, stores the map only when valid ranges were found, checks `dma-coherent`, calls `of_iommu_configure()`, and finally runs `arch_setup_dma_ops()`. If IOMMU setup is deferred, the function unwinds the temporary range map.

Uevent generation emits `OF_NAME`, `OF_FULLNAME`, optional `OF_TYPE`, each compatible string, compatible count, and aliases from the global alias list under `of_mutex`. Modalias generation reserves room for a newline or updates the uevent buffer in place. Bus-ID generation walks up parents until it can translate a `reg` address; if translation fails, it prepends node names until unique enough.

## Dependencies
The file depends on OF core matching and properties, OF address translation, OF IOMMU, reserved-memory APIs, DMA direct/range-map helpers, architecture DMA ops, platform device naming, and `of_private.h` for alias list and DMA-parent helpers.

## Integration Points
Platform, AMBA, SPI, I2C, and other OF-backed bus code call these helpers during device creation and driver binding. Module autoload uses generated modalias strings. DMA and IOMMU subsystems consume the configured masks, `dma_range_map`, bus limit, and MSI/IOMMU IDs.

## Risks
DMA behavior is sensitive to legacy fallback: when `force_dma` is true, devices may be configured despite missing `dma-ranges`. The function mutates masks in place and can leave a device with narrower masks than a driver expected. Restricted DMA pool setup is attempted only when IOMMU setup did not succeed. Uevent buffer accounting in `of_device_uevent_modalias()` depends on `env->buflen` already including the empty `MODALIAS=` terminator. Bus ID generation depends on address translation and can fall back to long parent-derived names.

## Test/Build Signals
Coverage is mostly integration-based through driver binding, DMA setup, and userspace modalias behavior. Build signals include dependencies on `CONFIG_HAS_DMA`, `CONFIG_DMA_RESTRICTED_POOL`, and IOMMU configuration. Runtime diagnostics include DMA mask warnings, restricted pool init warnings, and IOMMU debug messages.
