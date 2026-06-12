# Research: sources/linux/drivers/staging/media/ipu7/Kconfig

## Purpose
This file declares the `VIDEO_INTEL_IPU7` configuration option that enables the Intel 7th generation IPU staging media driver.

## Important APIs/Data Structures
- `config VIDEO_INTEL_IPU7` is a tristate option for building the driver built-in or as modules.
- Dependencies require ACPI or compile-test coverage, V4L2 video support, x86 with DMA, PCI, and a neutral dependency on `IPU_BRIDGE`.
- Selected symbols pull in auxiliary bus, IOVA, V4L2 subdev API, media controller, vb2 DMA-SG, and V4L2 fwnode support.

## Control Flow
Kconfig has no runtime control flow. Its selection logic controls whether the Makefile compiles the IPU7 core and ISYS modules.

## Dependencies
The option depends on kernel media, PCI, DMA, and x86 infrastructure. The selected symbols reflect code usage in the listed IPU7 bus, DMA, V4L2, and fwnode integration files.

## Integration Points
The corresponding `Makefile` builds `intel-ipu7` and `intel-ipu7-isys` when this option is enabled. Downstream probe depends on platform firmware/ACPI and PCI discovery.

## Risks
Missing dependencies can produce link or compile failures in less common configurations. Over-selecting symbols can force unrelated media infrastructure into builds, while under-selecting would leave required APIs unavailable.

## Test/Build Signals
Primary signals are `oldconfig/menuconfig` visibility and successful `CONFIG_VIDEO_INTEL_IPU7=m` or `=y` builds with the selected media dependencies.
