# Research: sources/linux/drivers/media/platform/atmel/Kconfig

## Purpose
This Kconfig fragment declares the Atmel media platform driver menu entry and the `VIDEO_ATMEL_ISI` option for enabling the Atmel Image Sensor Interface V4L2 capture driver.

## Important APIs/data structures
The key interface is the `config VIDEO_ATMEL_ISI` symbol. It is a tristate option named "ATMEL Image Sensor Interface (ISI) support" and selects `VIDEOBUF2_DMA_CONTIG` and `V4L2_FWNODE`.

## Control flow
Kconfig evaluation exposes this option only when platform media drivers, V4L2 video device support, OF support, and either `ARCH_AT91` or `COMPILE_TEST` are enabled. If selected as built-in or module, the Makefile can include `atmel-isi.o`.

## Dependencies
Direct dependencies are `V4L_PLATFORM_DRIVERS`, `VIDEO_DEV`, `OF`, and `ARCH_AT91 || COMPILE_TEST`. Selected dependencies align with the driver's DMA-contiguous vb2 queue and fwnode endpoint parsing.

## Integration points
The symbol is consumed by `sources/linux/drivers/media/platform/atmel/Makefile` to build `atmel-isi.o`. It also integrates with the wider media platform Kconfig hierarchy that sources this fragment.

## Risks
The Kconfig does not select all runtime requirements directly, such as sensor subdevice drivers or board device-tree graph descriptions. `COMPILE_TEST` can build the driver on non-AT91 systems, but runtime probing still needs matching hardware and OF endpoints.

## Test/build signals
Expected build signal is `CONFIG_VIDEO_ATMEL_ISI=y` or `m` causing `atmel-isi.o` compilation. Kconfig dependency failures will hide the option until required V4L2, OF, and platform-driver symbols are enabled.
