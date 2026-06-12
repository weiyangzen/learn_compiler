# Research: sources/linux/drivers/staging/media/deprecated/atmel/Kconfig

## Purpose
This Kconfig fragment defines deprecated staging options for Atmel/Microchip ISC and XISC V4L2 camera controller drivers and their shared base module.

## Important APIs/data structures
- `VIDEO_ATMEL_ISC` enables the SAMA5D2 ISC driver.
- `VIDEO_ATMEL_XISC` enables the SAMA7G5 extended ISC driver.
- `VIDEO_ATMEL_ISC_BASE` is a hidden tristate selected by both platform drivers for common code.
- Both user-visible options select media controller, V4L2 subdev API, DMA-contiguous vb2 memory, regmap MMIO, and V4L2 fwnode support.

## Control flow
Kconfig dependency resolution controls whether the deprecated drivers are available. Selecting either platform driver also selects the common base. The options are constrained to V4L platform drivers, video device support, common clock support, AT91 architecture or compile testing, and avoidance of the newer `VIDEO_MICROCHIP_ISC_BASE` unless compile testing.

## Dependencies
The fragment depends on Linux media, V4L2, common clock, regmap, and architecture symbols. It explicitly acknowledges conflict with the non-deprecated Microchip ISC base.

## Integration points
The symbols feed the local Makefile, which builds `atmel-isc.o`, `atmel-xisc.o`, and `atmel-isc-common.o`. They also expose deprecated driver choices in menuconfig under Atmel media platform drivers.

## Risks
Both visible options are marked deprecated and scheduled for removal by the beginning of 2026, so new integrations should avoid depending on them. The conflict guard with `VIDEO_MICROCHIP_ISC_BASE` means configuration combinations can differ under `COMPILE_TEST` versus real platform builds.

## Test/build signals
Build signals include `allyesconfig`/`COMPILE_TEST` coverage and successful module selection of the common base. Configuration tests should verify that selecting ISC or XISC pulls the required media/vb2/regmap dependencies.
