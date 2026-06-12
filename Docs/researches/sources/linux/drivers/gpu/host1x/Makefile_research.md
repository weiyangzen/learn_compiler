# Research: sources/linux/drivers/gpu/host1x/Makefile

## Purpose
Lists the host1x core objects and hardware-generation support files that form the Tegra host1x driver.

## Important APIs/Data Structures
The `host1x-y` composite includes bus, syncpoint, device, interrupt, CDMA, channel, job, debug, MIPI, fence, and hardware generation objects from host1x01 through host1x08. `host1x-$(CONFIG_IOMMU_API)` adds context support.

## Control Flow
There is no runtime flow. Build logic links the listed objects into `host1x.o` when `CONFIG_TEGRA_HOST1X` is enabled, and builds `context_bus.o` for `CONFIG_TEGRA_HOST1X_CONTEXT_BUS`.

## Dependencies
The Makefile depends on Kconfig symbols for host1x and IOMMU support. The object list reflects the host1x core's split across bus/client management, job submission, synchronization, and SoC-generation backends.

## Integration Points
This is the build integration point for Tegra host1x. The listed `bus.o` is the source covered in this work item and provides client/composite-device registration.

## Risks
Omitting a hardware generation or core object can break probe or link-time symbol resolution. IOMMU context support is conditional and must match configuration.

## Test/Build Signals
Kernel build with host1x enabled validates the core list. Link errors indicate missing symbols across host1x modules.
