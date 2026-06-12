# Research: sources/linux/drivers/vfio/cdx/Kconfig

## Purpose
This Kconfig file enables VFIO support for devices on the AMD CDX bus.

## Important APIs and Data Structures
It defines the tristate `VFIO_CDX`, which builds the CDX VFIO driver and selects `EVENTFD` for interrupt signaling.

## Control Flow
If `CDX_BUS` is available, users can enable `VFIO_CDX`. The symbol then controls the CDX subdirectory build in the VFIO Makefile and the local CDX Makefile.

## Dependencies
The direct dependency is `CDX_BUS`; eventfd support is selected automatically. Runtime implementation also requires CDX bus reset, bus mastering, MSI, and resource APIs in the C files.

## Integration Points
`VFIO_CDX` integrates the CDX bus with the VFIO framework, allowing CDX devices to be opened through VFIO user interfaces and bound to IOMMUFD/physical attach operations from the core.

## Risks
The option should remain hidden when CDX bus support is absent. Enabling it without generic MSI support still builds the main driver but uses stub IRQ helpers from `private.h`.

## Test and Build Signals
Expected signals include menu visibility only with `CDX_BUS`, successful `vfio-cdx` build, and correct inclusion of `intr.o` only when generic MSI IRQ support is configured.
