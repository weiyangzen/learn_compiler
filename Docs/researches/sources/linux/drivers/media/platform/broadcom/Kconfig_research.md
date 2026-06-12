# Research: sources/linux/drivers/media/platform/broadcom/Kconfig

## Purpose
This Kconfig fragment declares `VIDEO_BCM2835_UNICAM`, the Broadcom BCM283x/BCM271x Unicam CSI-2 receiver capture driver option.

## Important APIs/data structures
The main interface is the tristate `VIDEO_BCM2835_UNICAM` symbol. It selects media-controller support, V4L2 fwnode parsing, the V4L2 subdevice API, and videobuf2 DMA-contig support.

## Control flow
Kconfig exposes the option when building for `ARCH_BCM2835` or `COMPILE_TEST`, with common clock, PM, and V4L2 video-device support. If enabled, the directory Makefile builds `bcm2835-unicam.o`.

## Dependencies
Direct dependencies are `ARCH_BCM2835 || COMPILE_TEST`, `COMMON_CLK && PM`, and `VIDEO_DEV`. Selected dependencies reflect that Unicam is a media-controller graph driver with subdevices and DMA capture nodes.

## Integration points
The symbol is consumed by `sources/linux/drivers/media/platform/broadcom/Makefile`. It enables the driver described as directly controlling the CSI-2 receiver without VC4 firmware involvement.

## Risks
The option does not guarantee presence of a valid sensor driver or device-tree graph. `COMPILE_TEST` can validate compilation but cannot validate BCM283x/BCM271x runtime clock, PM, and CSI wiring assumptions.

## Test/build signals
Expected build output is `bcm2835-unicam.o` built-in for `y` or a `bcm2835-unicam.ko` module for `m`. Kconfig visibility confirms media controller, V4L2 subdevice, PM, and clock prerequisites are satisfied.
