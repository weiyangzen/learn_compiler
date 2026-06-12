# Research: sources/linux/drivers/media/pci/dt3155/Kconfig

## Purpose
This Kconfig entry controls build inclusion of the DataTranslation DT3155 frame grabber driver.

## Important APIs/Data Structures
It defines `CONFIG_VIDEO_DT3155` as a tristate option named "DT3155 frame grabber". It depends on PCI and the V4L2 video device core, and selects `VIDEOBUF2_DMA_CONTIG`.

## Control Flow
Kconfig exposes the option when dependencies are available. Selecting it ensures the contiguous-DMA videobuf2 backend required by `dt3155.c` is built.

## Dependencies
The dependencies mirror the driver's PCI probe and V4L2/VB2 capture implementation.

## Integration Points
The dt3155 Makefile builds `dt3155.o` when this symbol is enabled. The help text documents that the module name is `dt3155`.

## Risks
No media controller or subdevice options are selected because this is a direct frame grabber. Missing `VIDEOBUF2_DMA_CONTIG` would break buffer allocation, which the select prevents.

## Test/Build Signals
Menuconfig visibility, successful module build, and loading on matching PCI hardware are the expected signals.
