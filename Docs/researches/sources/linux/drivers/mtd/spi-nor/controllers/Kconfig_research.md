# Research: sources/linux/drivers/mtd/spi-nor/controllers/Kconfig

## Purpose
`spi-nor/controllers/Kconfig` defines configuration symbols for platform-specific SPI NOR controller drivers under the SPI NOR framework.

## Important APIs/Data Structures
- `SPI_HISI_SFC` enables the HiSilicon FMC SPI NOR flash controller driver.
- `SPI_NXP_SPIFI` enables the NXP LPC SPIFI controller driver.
- Both symbols are tristate and depend on `HAS_IOMEM` plus platform or `COMPILE_TEST` conditions.

## Control Flow
There is no runtime control flow. These symbols appear only when sourced from the parent SPI NOR Kconfig and control whether corresponding controller objects are built.

## Dependencies
`SPI_HISI_SFC` depends on `ARCH_HISI || COMPILE_TEST` and `HAS_IOMEM`. `SPI_NXP_SPIFI` depends on `OF`, `ARCH_LPC18XX || COMPILE_TEST`, and `HAS_IOMEM`.

## Integration Points
The symbols are consumed by `controllers/Makefile` to build `hisi-sfc.o` and `nxp-spifi.o`. They depend on parent `MTD_SPI_NOR` visibility through the sourced Kconfig context.

## Risks
Platform dependencies restrict normal visibility, so compile coverage relies on `COMPILE_TEST` for non-target architectures. Missing `OF` for NXP prevents binding-based probe support.

## Test/Build Signals
Configuration tests should cover native platform builds and `COMPILE_TEST` builds. Object selection should match the two symbols in `controllers/Makefile`.
