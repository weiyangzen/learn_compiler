# Research: sources/linux/drivers/mtd/spi-nor/controllers/Makefile

## Purpose
`spi-nor/controllers/Makefile` maps SPI NOR controller Kconfig symbols to their platform driver object files.

## Important APIs/Data Structures
- `obj-$(CONFIG_SPI_HISI_SFC) += hisi-sfc.o`
- `obj-$(CONFIG_SPI_NXP_SPIFI) += nxp-spifi.o`

## Control Flow
There is no runtime control flow. Kbuild includes the selected object files when their tristate symbols are enabled.

## Dependencies
This Makefile depends on the parent SPI NOR Makefile descending into `controllers/` and on Kconfig defining `CONFIG_SPI_HISI_SFC` and `CONFIG_SPI_NXP_SPIFI`.

## Integration Points
It is the build-time connection from controller Kconfig choices to the concrete platform driver implementations.

## Risks
The file is intentionally minimal; adding a controller Kconfig symbol without an object line prevents it from building. Conversely, stale object lines can fail builds if a source file is removed or renamed.

## Test/Build Signals
Build tests should verify `hisi-sfc.o` and `nxp-spifi.o` appear for `y` or `m` selections and are omitted when disabled.
