# Research: sources/linux/drivers/staging/media/atomisp/Kconfig

## Purpose
This file defines configuration for Intel Atom ISP staging camera support and the main AtomISP V4L2 driver.

## Important APIs/Data Structures
`menuconfig INTEL_ATOMISP` is a boolean depending on `X86`, `EFI`, `PCI`, `ACPI`, and `COMMON_CLK`, and selects `IOSF_MBI` and `MEDIA_CONTROLLER`. `config VIDEO_ATOMISP` is a tristate depending on video, Intel platform bridge/support symbols, PCI media support, PMIC opregion, and I2C; it selects V4L2 fwnode, videobuf2 vmalloc, and subdev API support.

## Control Flow
When `VIDEO_ATOMISP` is enabled, the file sources `drivers/staging/media/atomisp/i2c/Kconfig` to expose sensor-level drivers such as GC2235.

## Dependencies
The main dependencies are x86/ACPI/EFI/PCI platform support, common clock, media controller, V4L2, I2C, and Intel-specific bridge/power infrastructure.

## Integration Points
This file integrates the AtomISP PCI driver and its I2C sensor drivers into the staging media configuration tree.

## Risks
The dependency chain is narrow and platform-specific, so sensor drivers under this subtree are not generally useful without AtomISP. Build visibility for sensors depends on `VIDEO_ATOMISP`, not just I2C/V4L2.

## Test/Build Signals
Signals include `INTEL_ATOMISP` and `VIDEO_ATOMISP` visibility on supported x86 ACPI/PCI configs, and the I2C sensor submenu appearing only when `VIDEO_ATOMISP` is selected.
